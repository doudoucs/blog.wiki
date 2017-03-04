###一、memcache定义

1. Memcache:首字母大写，缓存系统的项目名称
2. Memcached:首字母大写，是缓存系统的主程序文件（字母d可以理解为daemon），以守护程序方式运行于一个或多个服务器中，随时接受客户端的连接操作，使用共享内存存取数据。
3. memecache客户端：memcache和memcached。
   memcache老客户端，memcached基于原生的c的
   libmemcached的扩展，更加完善.
   
4. MemCache虽然被称为”分布式缓存”，MemCache本身完全不具备分布式的功能，MemCache集群之间不会相互通信，所谓的”分布式”，完全依赖于客户端程序的实现。
5. 读写的一次过程：memcache有自己的路由算法，api将key输入路由算法，路由算法根据key+MemCache集群服务器列表 ,得到某一台服务器的IP+端口。在和指定的服务器通信将数据写入该服务器
 
###二、路由算法：Hash算法
**1. 余数hash算法**

**实现：**将key换算成HashCode，index = HashCode%num(服务器数量)

**缺点：**当分布式缓存集群需要扩容的时候，就难办了。扩容后，根据原有的hash算法，key命中的服务器会改变，导致缓存读取失败，并且缓存数据还仍存在旧命中的服务器中，占据内存。

**扩容解决办法：**：访问量低谷时进行扩容，重新启动服务器（数据消失）。然后模拟请求，预热缓存，使缓存服务器中的数据重新分布。



**2. 一致性Hash算法**

哈希环：
![](http://olvkl7ipg.bkt.clouddn.com/hash.png)

1).先构造一个长度为232的整数环（这个环被称为一致性Hash环）
2).根据服务器节点名称的Hash值,将缓存服务器节点放置在这个Hash环上
3）.然后根据需要缓存的数据的Key值计算得到其Hash值，然后在Hash环上顺时针查找距离这个Key值的Hash值最近的服务器节点，完成Key到服务器的映射查找。

**扩容：**：加一个服务器节点，只会影响一小部分数据的缓存。集群中缓存服务器节点越多，增加节点带来的影响越小。

###三、MemCache实现原理

1. MemCache的数据存放在内存，访问速度快，但服务器重启，数据消失。

2. 32位机器最多只能使用2GB的内存空间，64位机器可以认为没有上限(2的32次方=4GB，每个处理器可最多使用2GB专用内存，2的64次方=16TB 可以理解为无限大)

3. MemCache采用的内存分配方式是固定空间分配

![](http://olvkl7ipg.bkt.clouddn.com/mem_slab.png)

这张图片里面涉及了slab_class、slab、page、chunk四个概念，它们之间的关系是：

1、MemCache将内存空间分为一组slab

2、每个slab下又有若干个page，每个page默认是1M，如果一个slab占用100M内存的话，那么这个slab下应该有100个page

3、每个page里面包含一组chunk，chunk是真正存放数据的地方，同一个slab里面的chunk的大小是固定的

4、有相同大小chunk的slab被组织在一起，称为slab_class

1个slab(10M) = 10个page(1M) = 10 * 10485*chunk(100B字节)

###四、item

为实际存储数据的结构体，由两部分组成，属性信息和数据部分，数据部分包括cas，key和真实的value信息。


```
typedef struct _stritem {  
    struct _stritem *next;//item在slab中存储时，是以双链表的形式存储的,next即后向指针  
    struct _stritem *prev;//prev为前向指针  
    struct _stritem *h_next;//Hash桶中元素的链接指针  
    rel_time_t      time; //最近访问时间  
    rel_time_t      exptime;//过期时间  
    int             nbytes;//数据大小  
    unsigned short  refcount;//引用次数  
    uint8_t         nsuffix;    
    uint8_t         it_flags;    
    uint8_t         slabs_clsid;//标记item属于哪个slabclass下  
    uint8_t         nkey;       //key的长度  
    union {  
        uint64_t cas;  
        char end;  
    } data[];//真实的数据信息  
} item; 

```

![](http://olvkl7ipg.bkt.clouddn.com/mem_item.png)  
  

###五、总结：

1. 只要内存够大，可以存储无限个item

2. Key最大为250个字节，超过该长度无法存储。

3. item的最多为1M（item为key和value的组合一个page为1M,超过不存储）。

4. MemCache服务端是不安全的，比如已知某个MemCache节点，可以直接telnet过去，并通过flush_all让已经存在的键值对立即失效。

5. 不能够遍历MemCache中所有的item，因为这个操作的速度相对缓慢且会阻塞其他的操作。

6. MemCache的高性能源自于两阶段哈希结构：第一阶段在客户端，通过Hash算法根据Key值算出一个节点；第二阶段在服务端，通过一个内部的Hash算法，查找真正的item并返回给客户端。从实现的角度看，MemCache是一个非阻塞的、基于事件的服务器程序。

7. 源码控制失效时间最大为30天

8. LRU(最近最少使用)算法不是针对全局的，是针对slab的

###六、具体命令：

连接 telnet 127.0.0.1 11211
退出 quit

1. set是覆盖

2. add是新增,已存在的,新增则报错

3. flush_all 删除key，但不会删除item,仍然占有内存

**4. stats 列出当前MemCache服务器的状态**

   ![](http://olvkl7ipg.bkt.clouddn.com/men_stats.jpg)

   命中率=get_hits / (get_hits + get_misses) 
   
**5. Stats items 观察各slab的items的情况**

主要参数说明：

字段 | 解释
--------- | -------------
outofmemory| slab class为新item分配空间失败的次数。这意味着你运行时带上了-M或者移除操作失败
number | 存放的数据总数
age | 存放的数据中存放时间最久的数据已经存在的时间，以秒为单位
evicted | 不得不从LRU中移除未过期item的次数 
evicted_time | 自最后一次清除过期item起所经历的秒数，即最后被移除缓存的时间，0表示当前就有被移除，用这个来判断数据被移除的最近时间
evicted_nonzero | 没有设置过期时间（默认30天），但不得不从LRU中称除该未过期的item的次数


**6.stats slabs**

查看具体的每个slab存储信息（可根据slab的存储信息调整chunk的递增区间）

从Stats items中如果发现有异常的slab，则可以通过stats slabs查看下该slab是不是内存分配的确有问题。

属性名称 | 属性说明
--------- | -------------
chunk_size| 当前slab每个chunk的大小
chunk_per_page | 每个page能够存放的chunk数
total_pages | 分配给当前slab的page总数，默认1个page大小1M，可以计算出该slab的大小
total_chunks | 当前slab最多能够存放的chunk数，应该等于 
used_chunks | 已经被占用的chunks总数
free_chunks | 过期数据空出的chunk但还没有被使用的chunk数
free_chunks_end | 新分配的但是还没有被使用的chunk数
active_slabs | 活动的slab总数
total_malloced | 实际已经分配的总内存数，单位为byte，这个数值决定了memcached实际还能申请多少内存，如果这个值已经达到设定的上限(和stats settings中的maxbytes对比)，则不会有新的page被分配。

**7.查看、导出key：**

1). 一是先列出items:
stats items  获取itemid

```
STAT items:1:number 3
STAT items:1:age 180
```

2). 二是通过itemid取key，再加上一个参数：为列出的长度，0为全部列出
stats cachedump itemid 0

```
stats cachedump 1 0  -- 命令
ITEM key_3 [7 b; 1488508066 s]
ITEM key_2 [3 b; 1488508066 s]
ITEM key_1 [6 b; 1488508066 s]

get key_2    -- 根据key获取value
VALUE key_2 0 3
dou
END

导出key到文件
echo  "stats cachedump 29 0" | nc 127.0.0.1 11212 >/Users/jiaoyuan/vhost/memcache.log

```

###七、memcache和redis的区别

1. 存储方式  Memecache把数据全部存在内存之中，断电后会挂掉，数据不能超过内存大小。  Redis有部份存在硬盘上，这样能保证数据的持久性。

2. 数据支持类型  Memcache对数据类型支持相对简单（只能字符串）。  Redis有复杂的数据类型（字符串、列表、集合、对象等）。

3. 使用底层模型不同  它们之间底层实现方式 以及与客户端之间通信的应用协议不一样。  Redis直接自己构建了VM 机制（虚拟内存） ，因为一般的系统调用系统函数的话，会浪费一定的时间去移动和请求。

4. memcache只有1MB（1个page的大小），redis的value可以到达1GB。



















 
 
 
 
 
 
  


















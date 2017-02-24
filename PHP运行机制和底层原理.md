### 1. PHP的四层体系
![](http://olvkl7ipg.bkt.clouddn.com/7cc829d3gw1exyap8boh7j20ee0ep0tj.jpg)

* Zend引擎：

Zend整体用纯C实现，是PHP的内核部分，它将PHP代码翻译（词法、语法解析等一系列编译过程）为可执行opcode的处理并实现相应的处理方法、实现了基本的数据结构（如hashtable、oo）、内存分配及管理、提供了相应的api方法供外部调用，是一切的核心，所有的外围功能均围绕Zend实现。

* Extensions（扩展）：

围绕着Zend引擎，extensions通过组件式的方式提供各种基础服务，我们常见的各种内置函数（如array系列）、标准库等都是通过extension来实现。

* Sapi：

Sapi全称是Server Application Programming Interface，也就是服务端应用编程接口，Sapi通过一系列钩子函数，使得PHP可以和外围交互数据，这是PHP非常优雅和成功的一个设计，通过sapi成功的将PHP本身和上层应用解耦隔离。

常见的一些sapi有：apache2（mod_PHP）、fastcgi （nginx的php-fpm）、cli：命令行调用的应用模式

* 上层应用：

这就是我们平时编写的PHP程序，通过不同的sapi方式得到各种各样的应用模式，如通过webserver实现web应用、在命令行下以脚本方式运行等等。


### 2. PHP的执行流程

PHP脚本执行的步骤

请求->.php->词典扫描->语法解析->创建opcode->处理opcode(Zend虚拟机顺序执行这些指令)->响应

### 3. zend的核心数据结构 - HashTable

PHP的hash table具有如下特点：

* 支持典型的key->value查询
* 可以当做数组使用
* 添加、删除节点是O（1）复杂度
* key支持混合类型：同时存在关联数组合索引数组
* Value支持混合类型：array (“string”,2332)
* 支持线性遍历：如foreach

Zend hash table实现了典型的hash表散列结构，同时通过附加一个双向链表，提供了正向、反向遍历数组的功能。

* 散列结构：Zend的散列结构是典型的hash表模型，通过链表的方式来解决冲突。

* 双向链表：Zend hash table通过一个链表结构，实现了元素的线性遍历。理论上，做遍历使用单向链表就够了，之所以使用双向链表，主要目的是为了快速删除，避免遍历。


### 4. PHP的变量

PHP变量可以分为简单类型(int、string、bool)、集合类型(array resource object)和常量(const)。以上所有的变量在底层（Zend）都是同一种结构 zval。

![zval](http://olvkl7ipg.bkt.clouddn.com/zval.jpg)

#####Zval主要由三部分组成：

* type：指定了变量所述的类型

```
整数（long）、浮点数（double）、字符串（是由由指向实际数据的指针和长度结构体组成）、数组等。
```

* refcount：用来实现引用计数

```
在进行赋值操作时，zend将变量指向相同的zval同时ref_count++，在unset操作时，
对应的ref_count-1。只有ref_count减为0时才会真正执行销毁操作。
```

* is_ref：用来实现引用计数

```
如果是引用赋值，则zend会修改is_ref为1。
```


* value：核心部分，存储了变量的实际数据。

```
类型为：Zvalue_value类型，Zvalue_value是union,由此实现了弱类型。
```

#####写时拷贝

当PHP试图写入一个变量时，Zend若发现该变量指向的zval被多个变量共享，则为其复制一份ref_count为1的zval，并递减原zval的refcount，这个过程称为“zval分离”。可见，只有在有写操作发生时zend才进行拷贝操作，因此也叫copy-on-write(写时拷贝)。

#####PHP中的局部变量和全局变量是如何实现的？

对于一个请求，任意时刻PHP都可以看到两个符号表(symbol_table和active_symbol_table)，其中前者用来维护全局变量。后者是一个指针，指向当前活动的变量符号表，当程序进入到某个函数中时，zend就会为它分配一个符号表x同时将active_symbol_table指向a。通过这样的方式实现全局、局部变量的区分。

获取变量值：PHP的符号表是通过hash_table实现的，对于每个变量都分配唯一标识，获取的时候根据标识从表中找到相应zval返回。








### linux系统环境变量
1、环境变量的查看
```
echo $PATH(变量名) 查看具体变量
env  查看所有环境变量
set 查看所有本地定义的环境变量
unset可以删除指定的环境变量
```
2、设置变量的三种方法
（1）、在/etc/profile文件中添加变量【对所有用户生效(永久的)】
（2）、在用户目录下的.bash_profile文件中增加变量【对单一用户生效(永久的)】
（3）、直接运行export命令定义变量【只对当前shell(BASH)有效(临时的)】
注：修改文件后要想马上生效还要运行# source /etc/profile不然只能在下次重进此用户时生效。

### vim 常用命令
1、hjkl 左下上右    5h：左移5个字符
2、n+space   右移n个字符
3、0  行首  '\$'行尾
4、G 最后一行    gg  第一行    n+enter   向下n行
5、n1,n2s/word1/word2/g     替换   （$代表最后一行）
6、dd 删除一行    ndd 删除n行
7、yy复制一行   p向下粘贴一行   P向上粘贴一行
8、u   撤销
9、ctrl+r  重复上一个命令
1、！ ls -l  暂时离开vi 执行ls -l 命令
2、set nu    set nonu   设置、取消行号
3、:w filename  另存为   
4、 nx 向后删除n个字

### shell基本语法

shell可以通过其条件语句和循环语句等，把一系列linux命令结合在一起，形成一个相当于面向过程的程序。总括，shell是linux命令集的概称，是属于命令行的人机界面。

1、所有的变量都由字符串组成，并且您不需要对变量进行声明，直接赋值就可以，应用变量的话，用\$+变量名的形式。
```
num=10    不需要;结尾，可有可无
echo $num
echo ${num}nd 避免把numnd当成一个变量

```
2、
管道 |
重定向：将命令的结果输出到文件，而不是标准输出（屏幕）。
写入文件并覆盖旧文件 
加到文件的尾部，保留旧文件内容。
使用反短斜线(“\`”)可以将一个命令的输出作为另外一个命令的一个命令行参数。
```
grep '1234' error_log | wc -l 输出95
grep --color=auto `grep '1234' error_log | wc -l` error_log 查找95
```

3、条件
if ....; then 
.... 
elif ....; then 
.... 
else 
.... 
fi
通常用" [ ] "来表示条件测试。注意这里的空格很重要。要确保方括号的空格。 
[ -f "somefile" ] ：判断是否是一个文件 
[ -x "/bin/ls" ] ：判断/bin/ls是否存在并有可执行权限 
[ -n "$var" ] ：判断$var变量是否有值 
[ "$a" = "$b" ] ：判断$a和$b是否相等 ,注意“=”和变量之间要有空格。

4、快捷操作符
&& 并且
|| 或者
 #!/bin/sh 
mailfolder=/var/spool/mail/james 
[ -r "\$mailfolder" ]||{ echo "Can not read \$mailfolder" ; exit 1; } 
echo "$mailfolder has mail from:" 
grep "^From " $mailfolder
我们使用花括号以匿名函数的形式将两个命令放到一起作为一个命令使用

5、case



### 常用命令
1、cut  截取字符 

```
-b ：以字节为单位进行分割。这些字节位置将忽略多字节字符边界，除非也指定了 -n 标志。
-n ：取消分割多字节字符
-c ：以字符为单位进行分割。
-d ：自定义分隔符，默认为制表符。
-f  ：与-d一起使用，指定显示哪个区域。

cat tgang.log | cut -d ':' -f 2  

```
 
2、grep '搜寻字符串' filename
```
-I ：忽略大小写 
-c ：打印匹配的行数 
-l ：从多个文件中查找包含匹配项 
-v ：查找不包含匹配项的行 
-n：打印包含匹配项的行和行标 
--color=auto ：可以将找到的关键词部分加上颜色的显示喔
-r 递归查找目录

```

3、awk 

```
有三种方式调用awk

1.命令行方式
awk [-F  field-separator]  'commands'  input-file(s)
其中，commands 是真正awk命令，[-F域分隔符]是可选的。 input-file(s) 是待处理的文件。
在awk中，文件的每一行中，由域分隔符分开的每一项称为一个域。通常，在不指名-F域分隔符的情况下，默认的域分隔符是空格。

cat /etc/passwd |awk  -F ':'  '{print $1}'  用：分隔 （默认是空格分隔）$0则表示所有域,$1表示第一个域,$n表示第n个域

2.shell脚本方式
将所有的awk命令插入一个文件，并使awk程序可执行，然后awk命令解释器作为脚本的首行，一遍通过键入脚本名称来调用。
相当于shell脚本首行的：#!/bin/sh
可以换成：#!/bin/awk

3.将所有的awk命令插入一个单独文件，然后调用：
awk -f awk-script-file input-file(s)
其中，-f选项加载awk-script-file中的awk脚本，input-file(s)跟上面的是一样的。


```
      
3、sort  排序

```  
	-f :忽略大小写的差异,例如 A 不 a 规为编码相同;
	-b :忽略最前面的空格符部分;
	-M :以月份的名字排序,例如 JAN, DEC 等等排序方法; 	-n :使用『纯数字』进行排序(默讣是以文字型态排序癿);
	-r :反向排序;
	-u :就是 uniq ,相同的数据中,仅出现一行代表;
	 -t :分隔符,预设是用 [tab] 键来分割;
	-k :以那个区间 (field) 进行排序的意思
	
```  


4、uniq 去重复
```    
-i :忽略大小写字符的不同;  
-c :进行计数    去掉重复，只输出一行
```

5、wc    文件统计
```
-l :仅列出行
-w :仅列出多少字(英文单字); 
-m :多少字符;
``` 

6、tee 读取数据，输出文件，同时保存成文件
```
a :以累加的方式,将数据加入文件当中 

php -v | tee jy.log
php -v | tee -a jy.log
```


8、split  分割文件
```
-b(-C) :后面可接欲分割成的档案大小,可加单位,例如 b, k, m 等; 
-l :以行数进行分割。

split -l 100 jy.log jy_sp.log(分隔后的文件名)
	
```

9、sed 替换、查找文件指定内容
```
sed '1,2d' ab    删除第一行到第二行
sed '2,$d' ab    删除第二行到最后一行

删除匹配行 
sed -i '/匹配字符串/d'  filename

替换匹配行中的某个字符串
 sed -i '/匹配字符串/s/替换源字符串/替换目标字符串/g' filename

```

2、diff file1 file2 比较两个文档的不同
```
-b :忽略一行当中,仅有多个空白的差异(例如 "about me" 不 "about me" 规为相同
-B :忽略空白行的差异。
-i :忽略大小写的的同。
-c：使用纲要输出格式
-r或–recursive 　比较子目录中的文件
```

rmdir           删除空目录
tree             树形结构显示目录，需要安装tree包
pwd              显示当前目录
ln                  创建链接文件 （硬链接）
ln -s 源文件 目标文件 （软连接）
more、less  分页显示文本文件内容
Head tail  头尾显示文本文件内容


### linux系统管理命令
```
ps                  显示瞬间进程状态 ps -aux
du           查看目录大小du-h/home带有单位显示目录信息
df                  查看磁盘大小 df -h 带有单位显示磁盘信息
ifconfig          查看网络情况
ping                测试网络连通
netstat          显示网络状态信息
clear              清屏
alias  对命令重命名 如：alias showmeit="ps -aux" ，另外解除使用unaliax showmeit
kill   杀死进程，可以先用ps 或 top命令查看进程的id，然后再用kill命令杀死进程
```

### 打包压缩相关命令
```
gzip：
bzip2：
tar:                打包压缩
     -c              归档文件
     -x              压缩文件
     -z              gzip压缩文件
     -j              bzip2压缩文件
     -v              显示压缩或解压缩过程 v(view)
     -f              使用档名
tar -cvf /home/abc.tar /home/abc     只打包，不压缩
tar -zcvf /home/abc.tar.gz /home/abc  打包，并用gzip压缩
tar -jcvf /home/abc.tar.bz2 /home/abc 打包，并用bzip2压缩
当然，如果想解压缩，就直接替换上面的命令  tar -cvf  / tar -zcvf  / tar -jcvf 中的“c” 换成“x” 就可以了。

```

### 关机/重启机器
```
shutdown
     -r             关机重启
     -h             关机不重启
     now          立刻关机
halt               关机
reboot          重启
```

### 用户及用户组管理
/etc/profile     系统环境变量
bash_profile     用户环境变量
.bashrc          用户环境变量

```
sudo chown root:root 文件地址  更改文件的用户及用户组

```

### 文件权限管理
R           读         数值表示为4

W          写         数值表示为2

X           可执行  数值表示为1

-rw-rw-r--一共十个字符，分成四段。

第一个字符“-”表示普通文件；这个位置还可能会出现“l”链接；“d”表示目录

第二三四个字符“rw-”表示当前所属用户的权限。所以用数值表示为4+2=6

第五六七个字符“rw-”表示当前所属组的权限。所以用数值表示为4+2=6

第八九十个字符“r--”表示其他用户权限。所以用数值表示为2

所以操作此文件的权限用数值表示为662


      














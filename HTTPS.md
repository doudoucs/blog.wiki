### http和https的区别

https = http + TSL/ssL

![](http://olvkl7ipg.bkt.clouddn.com/HTTP)

HTTPS是加密传输协议，HTTP是明文传输协议;

HTTPS标准端口443，HTTP标准端口80;

HTTPS基于传输层，HTTP基于应用层;

<br>

### TCP三次握手

**字段解释：**

SYN：发起一个新连接

ACK：确认序号有效

FIN：释放一个连接

RST：重置连接

<br>

![](http://olvkl7ipg.bkt.clouddn.com/TCP_3.png)

1、Client请求建立连接（SYN=1），并告知序号seq=J

2、Server收到请求后，确认序号（SYN=1，ACK=1,ack=J+1）,随机产生一个值seq=K

3、Client确认检查ACK和ack的正确性，如果正确，将ACK=1,ack=K+1 发送给Server,服务端进行检查，如果正确，则连接建立

<br>

### TCP四次挥手（断开连接）
**每个方向都必须要单独进行关闭、因此需要客户端和服务端总共发送4个包以确认连接的断开**
<br>

![](http://olvkl7ipg.bkt.clouddn.com/TCP_4.png)

1、Client发送一个FIN = M ，用来关闭Client到Server的数据传送

2、Server收到FIN后，发送一个ACK = M +1 给Client

3、Server发送一个FIN，用来关闭Server到Client的数据传送

4、Client收到FIN后，Client进入TIME_WAIT状态，接着发送一个ACK给Server，ACK = k + 1，Server进入CLOSED状态。

<br>

**为什么建立连接是三次握手，而关闭连接却是四次挥手呢？**

**三次握手**：服务端在LISTEN状态下，收到建立连接请求的SYN报文后，把ACK和SYN放在一个报文里发送给客户端

**四次挥手**：当收到对方的FIN报文时，仅仅表示对方不再发送数据了但是还能接收数据，己方也未必全部数据都发送给对方了，所以己方可以立即close，也可以发送一些数据给对方后，再发送FIN报文给对方来表示同意现在关闭连接，因此，己方ACK和FIN一般都会分开发送

<br>


### 了解加密

1、非对称加密算法

```
指的是加密和解密采用不同的密钥的算法如RSA，DSA/DSS。RSA算法包括公钥和私钥，公钥加密的内容只能  由私钥解密，私钥加密的内容只能由公钥解密。公钥是公开的，私钥是私有的。

用来实现TLS/SSL的身份认证和密钥协商

```

2、对称加密算法
```
指的是加密解密采用相同的密钥如AES、RC4、3DES，加解密速度比非对称快。

用非对称加密算法协商好的秘钥对数据加密
```

3、散列HASH算法

```
针对通信内容的hash值的算法如MD5、SHA1、SHA256，用于确保内容的完整性

用于验证信息的完整性
```

**TLS的基本工作方式是：**客户端使用非对称加密与服务器进行通信，实现身份验证并协商对称加密使用的密钥，然后对称加密算法采用协商密钥对信息以及信息摘要进行加密通信，不同的节点之间采用的对称密钥不同，从而可以保证信息只能通信双方获取。


<br>


### PKI体系

非对称加密算法，无法保证服务器的合法性，因为公钥并不包含服务器的信息，会存在：中间人攻击和信息抵赖

![](http://olvkl7ipg.bkt.clouddn.com/RAS)

<br>

为了避免这种情况，需要引入第三方认证机构(CA)及证书，为使用者提供证书认证服务，这就是PKI体系。

<br>

![](http://olvkl7ipg.bkt.clouddn.com/ca)




<br>

### SSL/TLS握手

**1、Client Hello**

客户端向服务端发送 Client Hello 消息，这个消息里包含了一个客户端生成的随机数 Random1、客户端支持的加密套件（Support Ciphers）和 SSL Version 等信息。

**2、Server Hello**

服务端向客户端发送 Server Hello 消息，这个消息会从 Client Hello 传过来的 Support Ciphers 里确定一份加密套件，另外还会生成一份随机数 Random2。

**3、服务端证书（Certificate）下发**

服务端将自己的证书下发给客户端，让客户端验证自己的身份，客户端验证通过后取出证书中的公钥。

**4、客户端证书验证（Certificate Verify）**

客户端收到服务端传来的证书后，先从 CA 验证该证书的合法性，验证通过后取出证书中的服务端公钥，再生成一个随机数 Random3，再用服务端公钥非对称加密 Random3 生成私钥PreMaster Key。

**5、Client Key Exchange**

客户端将步骤4生成的PreMaster Key上传给服务端，服务端再用自己的私钥解出这个 PreMaster Key 得到客户端生成的 Random3。

至此，客户端和服务端都拥有 Random1 + Random2 + Random3，两边再根据同样的算法就可以生成一份秘钥，握手结束后的应用层数据都是使用这个秘钥进行对称加密。

**6、Change Cipher Spec(Client)**

客户端通知服务端后面再发送的消息都会使用前面协商出来的秘钥加密。

**7、Encrypted Handshake Message(Client)**

客户端将前面的握手消息生成摘要再用协商好的秘钥加密，这是客户端发出的第一条加密消息，对应的是 Client Finish 消息。

**8、Change Cipher Spec(Server)**

服务端通知客户端后面再发送的消息都会使用加密。

**9、Encrypted Handshake Message(Server)**
服务端也会将握手过程的消息生成摘要再用秘钥加密，这是服务端发出的第一条加密消息，对应的是 Server Finish 消息。

**10、Application Data**

双方已安全地协商出了同一份秘钥，所有的应用层数据都会用这个秘钥加密后再通过 TCP 进行可靠传输。

![](http://olvkl7ipg.bkt.clouddn.com/IMG_7854%2820170505-153334%29.jpg)

<br>
<br>

### https性能与优化

**1、HTTPS性能损耗**

(1).增加延时：一次完整的握手至少需要两端依次来回两次通信，至少增加延时2* RTT(往返时延)，利用会话缓存从而复用连接，延时也至少1* RTT*。

(2).消耗较多的CPU资源

HTTPS通信主要包括对对称加解密、非对称加解密，其中RSA的解密能力是当前困扰HTTPS接入的主要难题。


**2、HTTPS性能优化**

(1).CDN接入

(2).会话缓存

(3).硬件加速

(4).远程解密

(5).SPDY/HTTP2



	





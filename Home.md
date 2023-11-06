# jwt-rsa-utils
## 简介
`由于复杂的rsaAPI和jwtAPT，当我们需要实现采用RSA算法签名的jwt的时候就需要写很多的重复代码，因此jwt-rsa-utils可以简化token令牌的生成和校验`
## 基本操作
### 创建公钥和私钥
因为这个模块是rsa算法的签名，rsa是非对称加密，因此我们需要先生成公钥和私钥。
![image](https://github.com/2865179694/jwt-rsa-utils/assets/119147801/54cfb9f6-d753-4a95-ad58-d4840ca0f0e0)
之后在硬盘上就存在rsa_key.pub和rsa_key这两个文件，分别对应着公钥和私钥。
### 读取私钥和公钥
因为在我们使用rsa签名的时候是需要使用到公钥和私钥的，因此首先应该从文件中读取出来。
![image](https://github.com/2865179694/jwt-rsa-utils/assets/119147801/687ab738-9e80-448b-962a-09a3a9b426b4)
其中publicKeyFromFile 就是公钥，privateKeyFromFile 就是私钥。
### 生成token令牌
在读取完公钥和私钥之后，就需要生成token了。
![image](https://github.com/2865179694/jwt-rsa-utils/assets/119147801/9467dce3-7ea7-4485-8961-274081e1baab)
其中JWT.generateTokenSeconds有四个参数，第一个参数是需要存储的对象，第二给参数就是签名用到的私钥了，第三个参数就是token有效的时间，这里设置的是24小时，最后一个参数就是存储在body中的键的名字，默认是"auth"如果想使用默认的话该参数设置为null或者""即可。
### 校验token是否合法
判断token是否合法的话就看下一步转换的过程中是否会报错，如果是合法的token，那么就会解析成功。
### 获取token中的数据
![image](https://github.com/2865179694/jwt-rsa-utils/assets/119147801/5478297d-22a7-47fc-83d0-c7fbe6d85bd5)
其中有一个参数是token的过期时间，校验该token是否过期的话在校验的代码中判断时间即可。
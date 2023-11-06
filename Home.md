# jwt-rsa-utils
## 简介
`由于复杂的rsaAPI和jwtAPT，当我们需要实现采用RSA算法签名的jwt的时候就需要写很多的重复代码，因此jwt-rsa-utils可以简化token令牌的生成和校验`
## 基本操作
### 创建公钥和私钥
因为这个模块是rsa算法的签名，rsa是非对称加密，因此我们需要先生成公钥和私钥。
`    public void testGenerateKeyFile() throws NoSuchAlgorithmException, IOException {
        String pubFilename = "G:/key/rsa_key.pub";
        String priFilename = "G:/key/rsa_key";
        KeyGenerateUtils.generateKeyFile(pubFilename, priFilename, "heimibanfan", 2048);
    }`
之后在硬盘上就存在rsa_key.pub和rsa_key这两个文件，分别对应着公钥和私钥。
### 读取私钥和公钥
因为在我们使用rsa签名的时候是需要使用到公钥和私钥的，因此首先应该从文件中读取出来。
`    public void testGetKey() throws IOException, NoSuchAlgorithmException, InvalidKeySpecException {
        String pubFilename = "G:/key/rsa_key.pub";
        String priFilename = "G:/key/rsa_key";
        PublicKey publicKeyFromFile = RsaUtils.getPublicKeyFromFile(pubFilename);
        PrivateKey privateKeyFromFile = RsaUtils.getPrivateKeyFromFile(priFilename);
        System.out.println(publicKeyFromFile);
        System.out.println(privateKeyFromFile);
    }`
其中publicKeyFromFile 就是公钥，privateKeyFromFile 就是私钥。
### 生成token令牌
在读取完公钥和私钥之后，就需要生成token了。
`    public void testGenerateToken() throws IOException, NoSuchAlgorithmException, InvalidKeySpecException {
        String priFilename = "G:/key/rsa_key";
        PrivateKey privateKeyFromFile = RsaUtils.getPrivateKeyFromFile(priFilename);
        User user = new User();
        user.setUsername("heimibanfan");
        user.setRole("role_admin");
        String token = JWT.generateTokenSeconds(user, privateKeyFromFile, 60 * 60 * 24, "user");
        System.out.println(token);
    }`
其中JWT.generateTokenSeconds有四个参数，第一个参数是需要存储的对象，第二给参数就是签名用到的私钥了，第三个参数就是token有效的时间，这里设置的是24小时，最后一个参数就是存储在body中的键的名字，默认是"auth"如果想使用默认的话该参数设置为null或者""即可。
### 校验token是否合法
判断token是否合法的话就看下一步转换的过程中是否会报错，如果是合法的token，那么就会解析成功。
### 获取token中的数据
`    public void testGetPayload() throws IOException, NoSuchAlgorithmException, InvalidKeySpecException {
        String token = "eyJhbGciOiJSUzI1NiJ9.eyJ1c2VyIjoie1widXNlcm5hbWVcIjpcImhlaW1pYmFuZmFuXCIsXCJyb2xlXCI6XCJyb2xlX2FkbWluXCJ9IiwianRpIjoiWkRNellURXdZemN0TWpneE1DMDBOakE0TFRnME5qVXRaakV3WWpFek9UUTRZbU0zIiwiZXhwIjoxNjk5MzU2ODE1fQ.bpDrj_fEYtwP_e2KLnqdvHx53Sa53UQVSnmuveQVjW2UNiCKc1Pdb2W-l0pASYzVqTteGpttbyM54J8XPbr7zpxPKimjCS-G2KjM8r3OHlf2BJGmtYGuyvE5-Kb-JxKVT1XtraR9iZttalPxRJ3HeYZETdnRe6xpTfPc9pKFvjirGHSFD1supd6wjxq3vOKSa1ALRur6hV_qPIYtAANltNePSv_yq12AmKmxpV5XnoGPhKwzjM5Fsj0J06MelUjjPfqsx_zP6G-TKesJdj7jy-OdXHPO-qUmKT7Im3aSX2IolDLafaalosl_stUmjR0-oxlnkarxZdqviNhBaYAF5g";
        String pubFilename = "G:/key/rsa_key.pub";
        PublicKey publicKeyFromFile = RsaUtils.getPublicKeyFromFile(pubFilename);
        Payload<User> user = JWT.getPayload(token, publicKeyFromFile, User.class, "user");
        System.out.println(user);
    }`
其中有一个参数是token的过期时间，校验该token是否过期的话在校验的代码中判断时间即可。
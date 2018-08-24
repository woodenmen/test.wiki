1。代理自己配置，省略


2.检查gradle.properties文件的内容

http 和https都要配置

3.https证书导入JDK的cacerts中:
地址栏后面那个锁点开后就是查看证书。
方法: 使用IE浏览器访问https://repo1.maven.org , 点击地址栏的"查看证书"->"证书路径"->选择华为根证书->"查看证书"->"复制文件"->"Base64编码X.509"保存到本地. 
android和java都要导入 JAVA_HOME
C:\Program Files\Android\Android Studio\jre\bin>keytool -import -trustcacerts -alias huaweiproxy -file D:\log\cert.cer  -keystore "C:\Program Files\Android\Android Studio/jre/jre/lib/security/cacerts"

C:\Program Files\Android\Android Studio\jre\bin>keytool -import -trustcacerts -alias huaweiproxy -file D:\log\cert.cer  -keystore "C:\Program Files\Java\jdk1.8.0_131/jre/lib/security/cacerts"

4.重启
密码 changeit
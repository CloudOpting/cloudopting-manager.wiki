To install the development enviroment is adviced to follow the following steps:
# Environment
The development environment is a CentOS 7 workstation.

## Install JAVA

### set the security provider to use HTTPS SNAPSHOT maven repositories
Development uses some SNAPSHOT repositories since the projects needs to be on the edge of the newest release to benefit from bug fixing and new features considering that the components used are very dynamic in the OSS echosystem

The rpoblem that we have with the current java version is that there is a problem in the keys exchange between maven and the web site resulting in the inability to download the required libraries.

To overcome this problem the following steps are needed:

1. Download from BouncyCastle the libs: [bcprov-ext-jdk15on-152.jar](https://www.bouncycastle.org/download/bcprov-ext-jdk15on-152.jar) and [bcprov-jdk15on-152.jar](https://www.bouncycastle.org/download/bcprov-jdk15on-152.jar)

2. Place them in /etc/alternatives/java_sdk/jre/lib/ext

`/etc/alternatives/java_sdk/jre/lib/ext
cp /home/gioppo/Downloads/bcprov-ext-jdk15on-152.jar /etc/alternatives/java_sdk/jre/lib/ext/bcprov-ext-jdk15on-152.jar`

3. Modify the file 

`nano /etc/alternatives/java_sdk/jre/lib/security/java.security`

`Locate the “security.provider” section. 
Keep security.provider.1=sun.security.provider.Sun
Locate “security.provider.2″ and make that “security.provider.3″. 
Do this for all the remaining “security.provider.n” values.
Set “security.provider.2″ to org.bouncycastle.jce.provider.BouncyCastleProvider
security.provider.2=org.bouncycastle.jce.provider.BouncyCastleProvider`

## Install STS


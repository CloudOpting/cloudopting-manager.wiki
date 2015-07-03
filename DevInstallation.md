To install the development enviroment is adviced to follow the following steps:
# Environment
The development environment is a CentOS 7 workstation.

Is better to start with an updated machine

If needed set the proxy for the yum
`nano /etc/yum.conf`
Than update  
`yum update`  
`reboot`   
Than install the epel repo and install some package to better work with VirtualBox
`yum install epel-release`  
`yum groupinstall "Development Tools"`  
`yum install kernel-devel`  
`yum install dkms`  
`reboot`  
###  Install VirtualBox additions
`cd /run/media/`  
`cd VBOXADDITIONS_4.3.26_98988/`  
`./VBoxLinuxAdditions.run`  
`reboot`  

### Prepare the Docker environment
`nano /etc/yum.repos.d/virt7-testing.repo`  
Write the following content:  
`[virt7-testing]   
name=virt7-testing   
baseurl=http://cbs.centos.org/repos/virt7-testing/x86_64/os/   
enabled=1   
gpgcheck=0`

`yum install docker`
`systemctl enable docker`
`systemctl start docker`

`ls -lat /var/run/docker.sock`   
`chown root:gioppo /var/run/docker.sock`   
`ls -lat /var/run/docker.sock`
`nano /etc/selinux/config`

### Prepare puppet
`rpm -ivh https://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm`   
`yum install puppet`   
`gem install r10k`   


Prepare the CloudOpting folders:
`mkdir /cloudOptingData`  
`chown user:user /cloudOptingData/`  
`curl -L https://github.com/docker/compose/releases/download/1.3.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose`  
`chmod +x /usr/local/bin/docker-compose`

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


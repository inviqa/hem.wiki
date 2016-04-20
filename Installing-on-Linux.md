Hem can be installed on Linux distributions that support apt and yum repositories.

## Installation methods on Linux

### Debian

```
wget -qO - https://dx6pc3giz7k1r.cloudfront.net/GPG-KEY-inviqa-tools | sudo apt-key add -
echo "deb https://dx6pc3giz7k1r.cloudfront.net/repos/debian <one of squeeze|wheezy|jessie> main" | sudo tee /etc/apt/sources.list.d/inviqa-tools.list
sudo apt-get update
sudo apt-get install hem
```

### Ubuntu

```
wget -qO - https://dx6pc3giz7k1r.cloudfront.net/GPG-KEY-inviqa-tools | sudo apt-key add -
echo "deb https://dx6pc3giz7k1r.cloudfront.net/repos/ubuntu <one of precise|trusty> main" | sudo tee /etc/apt/sources.list.d/inviqa-tools.list
sudo apt-get update
sudo apt-get install hem
```

Note if using a later version of Ubuntu, just use trusty as the distribution
above, as the only dependency is glibc, which is mostly forwards compatible.

### RHEL/CentOS/OEL/SL

```
sudo wget -O /etc/yum.repos.d/inviqa-tools.repo https://dx6pc3giz7k1r.cloudfront.net/repos/el6/inviqa-tools.repo
sudo yum install hem
```

Note if using a version of Fedora, the same as above can also be used, as the
only dependency is glibc, which is mostly forwards compatible.

## After installation

After installation, follow [Adding Ruby and Hem installed Gems to the path](https://github.com/inviqa/hem/wiki/Adding-Ruby-and-Hem-installed-Gems-to-the-path)

## Upgrading

### Debian/Ubuntu

```
sudo apt-get update
sudo apt-get upgrade hem
```

### RHEL/CentOS/OEL/SL

```
sudo yum update hem
```

## System prerequisites

Hem is a self-contained install for it's language-specific requirements, however
additional tools need to be available, which should be installed separately.


Tools that need to be on the path:

- ssh
- tar
- git
- [vagrant (1.5.0+)](http://www.vagrantup.com/downloads.html)

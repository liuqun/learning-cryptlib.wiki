问题1: 什么是Cryptlib?
https://www.cs.auckland.ac.nz/~pgut001/cryptlib/

问题2: 如何安装?
答: Fedora下可以通过yum安装Cryptlib:
```
sudo yum install cryptlib-devel
```
```
sudo yum builddep cryptlib
```
通过src.rpm包编译:
```
yum download --source cryptlib
rpm -ivh cryptlib*.src.rpm
rpmbuild -bb $HOME/rpmbuild/SPECS/cryptlib.spec
```

Cryptlib源码包下载地址:
- ftp://ftp.franken.de/pub/crypt/cryptlib/
 其中包括[Cryptlib开发手册](ftp://ftp.franken.de/pub/crypt/cryptlib/manual.pdf)和源码包[cl3431.zip](ftp://ftp.franken.de/pub/crypt/cryptlib/cl3431.zip)

Cryptlib官方提供的样例代码:
- http://www.cryptlib.com/security-software/programming-code-examples
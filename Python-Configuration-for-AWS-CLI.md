# Python Configuration
**python 2.7.5**
---
Use standard yum repository to install 2.7.5 on CentOS VM. 
```
# yum -y install python
# yum -y install python-pip

# which python
/bin/python

# python -V
Python 2.7.5
```
**python 3**
---
Add following entry to local yum repository.
```
# yum -y install https://centos7.iuscommunity.org/ius-release.rpm
# yum -y install python36u
```

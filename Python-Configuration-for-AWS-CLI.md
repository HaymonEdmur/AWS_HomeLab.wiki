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
**Create Python virtual environment and install AWS cli** (Avoid root account. Create non-root account for this)
```
$ ls -1 /bin/python*
/bin/python
/bin/python2
/bin/python2.7
/bin/python3.6
/bin/python3.6m

$ mkdir AWS
$ python3.6 -m venv AWS
```
** Install AWS cli to virtual environment **
```
$ source AWS/bin/activate
$ pip install awscli
$ which aws 
~/AWS/bin/aws
$ aws
aws
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help
aws: error: the following arguments are required: command

```


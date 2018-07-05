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


$ aws ec2 describe-regions --output table
----------------------------------------------------------
|                     DescribeRegions                    |
+--------------------------------------------------------+
||                        Regions                       ||
|+-----------------------------------+------------------+|
||             Endpoint              |   RegionName     ||
|+-----------------------------------+------------------+|
||  ec2.ap-south-1.amazonaws.com     |  ap-south-1      ||
||  ec2.eu-west-3.amazonaws.com      |  eu-west-3       ||
||  ec2.eu-west-2.amazonaws.com      |  eu-west-2       ||
||  ec2.eu-west-1.amazonaws.com      |  eu-west-1       ||
||  ec2.ap-northeast-2.amazonaws.com |  ap-northeast-2  ||
||  ec2.ap-northeast-1.amazonaws.com |  ap-northeast-1  ||
||  ec2.sa-east-1.amazonaws.com      |  sa-east-1       ||
||  ec2.ca-central-1.amazonaws.com   |  ca-central-1    ||
||  ec2.ap-southeast-1.amazonaws.com |  ap-southeast-1  ||
||  ec2.ap-southeast-2.amazonaws.com |  ap-southeast-2  ||
||  ec2.eu-central-1.amazonaws.com   |  eu-central-1    ||
||  ec2.us-east-1.amazonaws.com      |  us-east-1       ||
||  ec2.us-east-2.amazonaws.com      |  us-east-2       ||
||  ec2.us-west-1.amazonaws.com      |  us-west-1       ||
||  ec2.us-west-2.amazonaws.com      |  us-west-2       ||
|+-----------------------------------+------------------+|
```


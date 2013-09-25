### RPM install for CentOS 6

```
# add the DAMSL and EPEL (for extra dependencies)
my_host> cd /etc/yum.repos.d
my_host> wget http://damsl.cs.indiana.edu/yum/damsl-centos-6.repo
my_host> wget http://damsl.cs.indiana.edu/yum/epel-6.repo

my_host> cd /etc/pki/rpm-gpg
my_host> wget http://damsl.cs.indiana.edu/yum/RPM-GPG-KEY-damsl-6
my_host> wget http://damsl.cs.indiana.edu/yum/RPM-GPG-KEY-EPEL-6

my_host> yum install dlt
```

### Running an IBP server

 * init script to be added
 * IBP server configuration: [link](https://github.com/datalogistics/ibp_server/blob/master/README)

```
my_host> ibp_server -c /etc/ibp.cfg
```
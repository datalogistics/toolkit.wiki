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

### Running BLiPP to register depot status
 * init script to be added
 * Edit the following config file on the install host:

```
> vi /etc/periscope/blippd.conf

Set unis_url and ms_url to http://dresci.incntre.iu.edu:8888
Update the [IBP watcher] section to configure any specific process information for your host.
In particular, edit service_accesspoint to match your host.

Start BLiPP:
> blippd &> /dev/null &
```

 * After a few minutes, the IBP depot service should be registered with UNIS.  A quick status check can be had at the this URL: http://dresci.incntre.iu.edu:8888/services?serviceType=ibp&limit=2
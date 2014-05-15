### RPM install for CentOS 6

```
# add the DAMSL and EPEL (for extra dependencies)

Option #1:
my_host> yum-config-manager --add-repo http://www.data-logistics.org/yum/damsl-centos-6.repo
my_host> yum-config-manager --add-repo http://www.data-logistics.org/yum/epel-6.repo
my_host> rpm --import http://www.data-logistics.org/yum/RPM-GPG-KEY-damsl-6
my_host> rpm --import http://www.data-logistics.org/yum/RPM-GPG-KEY-EPEL-6
my_host> yum check-update

Option #2
my_host> cd /etc/yum.repos.d
my_host> wget http://www.data-logistics.org/yum/damsl-centos-6.repo
my_host> wget http://www.data-logistics.org/yum/epel-6.repo

my_host> cd /etc/pki/rpm-gpg
my_host> wget http://www.data-logistics.org/yum/RPM-GPG-KEY-damsl-6
my_host> wget http://www.data-logistics.org/yum/RPM-GPG-KEY-EPEL-6

Install the DLT packages:
my_host> yum install dlt
```

### Update repository
In case you already have this repository installed, make sure that your repository cache is up to date.
```
my_host> yum clean all
my_host> yum check-update
```

### IBP server
#### Installing ibp server
```
my_host> yum install accre-ibp-server-phoebus
```
#### Configure ibp.cfg
 * If you do not have ibp.cfg configured, it would be easy to do with auto configuration tool given below. If you already have a valid cfg file, then you will need to add unis related configurations into that. Make sure ibp_server version that you are using supports unis registration (todo: how do we verify that?)
```
[unis]
name = IBP Server
type = ibp_server
endpoint = https://dlt.incntre.iu.edu:9000
protocol_name= ibp
registration_interval = 120
publicip = <your_machine_ip>
publicport = <ibp_port>
use_ssl = 1
client_certfile=/var/ssl/dlt-client.crt
client_keyfile=/var/ssl/dlt-client.key
```
 * Download [ibp configure utility](https://raw.githubusercontent.com/datalogistics/ibp_server/master/misc/ibp_configure.py).
 * Make is executable
```
my_host> mychmod +x ibp_configure.py 
```
 * Install dependency. (todo: add it in rpm)
```
my_host> yum install python-argparse
```
 * Edit the ibp_configure.py to set appropriate values for following variables. We keep dlt UNIS to be secure to avoid abuse. You need to obtain dlt-client.key and crt from us (Amey/Ezra). [TODO: Need to uploaded secure location)
```
# endpoint should start with https if ssl enabled at UNIS
# otherwise should start with http
UNIS_ENDPOINT = "https://dlt.incntre.iu.edu:9000"    
UNIS_SSL_ENABLED = True
UNIS_SSL_KEY = "/var/ssl/dlt-client.key"   # location of SSL key
UNIS_SSL_CERT = "/var/ssl/dlt-client.crt"  # location of ssl certificate
```

 * Run the configuration utility with following options
```
my_host>  ./ibp_configure.py --public_ip <public_ip> --root <path where ibp_server binaries are installed> --resource <path where resources for ibp_server are to be created> -u --sleep 0
```
 * Consult [IBP server configuration guide](https://github.com/datalogistics/ibp_server/blob/master/README) for more information

#### Start the server
 * Start ibp_server
```
my_host> ibp_server -d /etc/ibp.cfg
```
 * Check log that it has started correctly by checking log at /var/log/ibp-server.log. Check that there is no unis registration error reported.
 * You can check ibp_server stats using get_version command
```
my_host> get_version <interface_name> <port_number>
```

### Running BLiPP to register depot status
 * Install BLiPP from rpm.
```
my_host> yum install blipp
```
 * Create /etc/periscope/blipp_default.json as follows; Replace IBP_SERVER_IP & IBP_SERVER_PORT with appropriate values.
```
{
    "status": "ON",
    "serviceType": "ps:tools:blipp",
    "name": "blipp",
    "ttl": 100000,
    "location":{"institution": "DLT"},
    "description": "BLiPP running on for DLT IBP Server",
    "properties": {
	"configurations": {
	    "unis_url":"https://dlt.incntre.iu.edu:9000",
	    "use_ssl": true,
            "ssl_cert": "/var/ssl/dlt-client.crt",
            "ssl_key": "/var/ssl/dlt-client.key",
	    "ssl_cafile": "",
	    "probe_defaults":
	    {"collection_schedule":"builtins.simple",
	     "schedule_params": {"every": 2},
	     "reporting_params": 8,
	     "collection_size":10000000,
	     "collection_ttl":1500000,
	     "ms_url": "https://dlt.incntre.iu.edu:9001"
	    },
	    "probes":{
		"cpu":{
		    "probe_module": "cpu",
		    "kwargs":{"proc_dir":"/proc"}
		},
		"net":{
		    "probe_module": "net",
		    "kwargs":{"unis_url": "https://dlt.incntre.iu.edu:9000"}
		},
		"mem": {
		    "probe_module": "mem",
		    "kwargs":{}
		},
                "ibp_cmd_line_prob": {
                    "probe_module": "cmd_line_probe",
                    "command": "get_version IBP_SERVER_IP IBP_SERVER_PORT",
                    "regex": "Total resources.*Used:\\s+(?P<used>\\d+).*Free:\\s+(?P<free>\\d+).*",
                    "eventTypes": {"used": "ps:tools:blipp:ibp_server:resource:usage:used",
                        "free": "ps:tools:blipp:ibp_server:resource:usage:free"}
                }
	    }
	},
	"summary": {
	    "metadata": []
	}
    }
}
```

 * Start BLiPP:
```
my_host> sudo blippd -c /etc/periscope/blipp_default.json &>/tmp/blipp.log &
```
 * Check that BLiPP has started correctly.
```
my_host> tail -f /tmp/blipp.log
```

 * After a few minutes, the IBP depot service should be registered with UNIS and should appear on [monitor node](http://dlt.incntre.iu.edu/monitor/).

### UNIS
#### Installation and configuration
Refer [Installation & configuration guide] (https://github.com/periscope-ps/unis/blob/master/README.org). Refer [SSL configuration tutorial](https://github.com/periscope-ps/unis/wiki/How-to-create-test-certificates-for-ssl-enabled-UNIS) to enable SSL on UNIS.
#### Access SSL enabled UNIS
In order to access UNIS when protected by SSL, you need to install UNIS CA generated client certificate. Most of the modern browser, now, understand PKCS format. Obtain dlt-client.pfx file from dlt mailing list and import in your browser. Now try to access https://dlt.incntre.iu.edu:9000/

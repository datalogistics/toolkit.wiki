* Note: for further assistance, please email data-logistics@googlegroups.com

### RPM install for CentOS 6

* Install the yum-config-manager 
```
sudo yum install yum-utils
```

* Add the DAMSL and EPEL (for extra dependencies)
```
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

```

### Update repository
In case you already have this repository installed, make sure that your repository cache is up to date.
```
my_host> yum clean all
my_host> yum check-update
```

### DLT Meta Package
 * To get all the packages in the DLT, run:
```
my_host> yum install dlt
```
 * This will install the IBP depot, Periscope monitoring, and Phoebus/XSP components.
 * Individual component installation and configuration instructions are below.

### IBP server
#### Configure ibp.cfg
 * If you have an existing configuration file, replace /etc/ibp.cfg and start the ibp_server:
```
my_host> /etc/init.d/ibp-server start
or
my_host> service ibp-server start
```

 * The ibp_server RPM comes with a configuration script that can create depot resources and install an initial ibp.cfg:
```
my_host> ibp_configure.py --help
```

 * Run without any arguments, the script will configure the depot as follows:
  * DBs will be installed in /tmp/ibp_resources
  * Max advertised storage size will be 8GB
  * Log messages will be written to /var/log/ibp_server.log

 * See the script usage output for more details
 * In addition, the ibp_configure.py script, as well as the ibp.cfg file, can be edited directly to create a more custom configuration.
 * Consult [IBP server configuration guide](https://github.com/datalogistics/ibp_server/blob/master/README) for more information


**Verify running ibp_server**
 * Check log that it has started correctly by checking log at /var/log/ibp-server.log
 * You can check ibp_server stats using get_version command
```
my_host> get_version <interface_IP> <port_number>
```

### Configuring your depot to register with UNIS

 * The ibp_server may register to a global UNIS instance so we can track and advertise running depots.  The UNIS service is secured via SSL, so you will need to request a client certificate.
 * Email <ezkissel@indiana.edu> for access to these certificates files.
 * A UNIS instance for DLT is running at https://dlt.incntre.iu.edu:9000
 * Once ready, edit the ibp_configure.py script to set appropriate values for the following variables. 
```
# endpoint should start with https if ssl enabled at UNIS
# otherwise should start with http
UNIS_ENDPOINT = "https://dlt.incntre.iu.edu:9000"    
UNIS_SSL_ENABLED = True
UNIS_SSL_KEY = "/var/ssl/dlt-client.key"   # location of SSL key
UNIS_SSL_CERT = "/var/ssl/dlt-client.crt"  # location of ssl certificate
```

 * Re-run ibp_configure.py to update ibp.cfg and restart the service.
 * Alternatively, the UNIS configuration section can be copied into an existing ibp.cfg with appropriate values:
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

### Running BLiPP to register depot status
 * Install BLiPP from repository.  This package is already available with the dlt install.
```
my_host> yum install blipp
```
 * Create /etc/periscope/blipp_default.json as follows and replace IBP_SERVER_IP & IBP_SERVER_PORT with appropriate values.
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
	     "collection_size":100000,
	     "collection_ttl":1500000,
	     "ms_url": "https://dlt.incntre.iu.edu:9001"
	    },
	    "probes":{
                "net":{
                    "probe_module": "net",
                    "kwargs":{"unis_url": "https://dlt.incntre.iu.edu:9000"}
                 },
                "ibp_server": {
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
 * Optionally one more check would be go https://dlt.incntre.iu.edu:9000/services. Find your IBP depot by its public ip.  

### UNIS (optional for local installations)
#### Installation and configuration
Refer [Installation & configuration guide] (https://github.com/periscope-ps/unis/blob/master/README.org). Refer [SSL configuration tutorial](https://github.com/periscope-ps/unis/wiki/How-to-create-test-certificates-for-ssl-enabled-UNIS) to enable SSL on UNIS.
#### Access SSL enabled UNIS
In order to access UNIS when protected by SSL, you need to install UNIS CA generated client certificate. Most of the modern browser, now, understand PKCS format. Obtain dlt-client.pfx file from dlt mailing list and import in your browser. Now try to access https://dlt.incntre.iu.edu:9000/

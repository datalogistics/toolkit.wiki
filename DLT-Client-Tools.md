### Important Links
* DLT Lbone Server - dlt.incntre.iu.edu (default port 6767)
* DLT Monitor page - http://dlt.incntre.iu.edu/monitor


### Install LORS tool
Install the LORS tool from repository
```
my_host> yum install lors
```
### Prerequisite
 * Create your own _~/.xndrc_ or run the LoRS setup utility after installing the RPM above:

```
my_host> lors_setup.sh
...
```

### LBone _lite_ server

The LBone provides a list of depots known to the UNIS registration and topology service.  The LoRS client tools contact the LBone when uploading and downloading files.

### Using LoRS client tools

```
lors-upload
---------------------------------------------------------------------
Syntax:  lors_upload --lbone-host=<lbone_host> -f <file_to_be_uploaded> <options>
Example: lors_upload --lbone-host=dlt.incntre.iu.edu -f /tmp/test_file
```

Note: An .xnd file will be generated when you upload the file using lors_upload.  This _exnode_ file contains metadata about how your file has been distributed across available depots.  

```
lors-download
---------------------------------------------------------------------
Syntax: ./lors_download -f <xnd_file_location> -o <file_name>
Example: ./lors_download -f test_file.xnd -o test_file

```


### Monitoring:
Monitoring helps us to determine the load across various depots in a web-based format. This page can be reached at [dlt.incntre.iu.edu/monitor](dlt.incntre.iu.edu/monitor) . When you upload or download, you will see spike in traffic for the given node.
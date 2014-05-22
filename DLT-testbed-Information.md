### Important Links
* DLT Monitor page - http://dlt.incntre.iu.edu/monitor
* DLT Lbone Lite - dlt.incntre.iu.edu (default port)

### Install LORS tool
Install the LORS tool from repository
```
my_host> yum install lors
```
### Prerequisite
```
mv ~/.xndrc ~/.xndrc_bk
touch ~/.xndrc
Note: Above step is not strictly necessary but that is how I have tested it.
```

### Depots:
1. 6 depots at Boston geni aggregate containing latest ibp_server code (this might go down if geni resources expire. In that case, we need to allocate new resources)
2. 1 dedicated depot at dresci.incntre.iu.edu (default ibp port)

### Lors-tools support
We have kept DMS (data manager service) and lbone-lite at dlt.incntre.iu.edu.  So lors-upload and lors-download can be used to interact with it. 
```
Lors-upload
---------------------------------------------------------------------
Syntax:  lors_upload --lbone-host=<lbone_host> -f <file_to_be_uploaded> <options>
Example: lors_upload --lbone-host=dlt.incntre.iu.edu -f /home/amey/gcf-2.5.tar.gz -n -V 1
Note:    Do not forget -n option. Basically that ignores all kinds of encryption while uploading the file. This is not strictly necessary if you have encryption settings ~/.xndrc.
```
```
Lors-download
---------------------------------------------------------------------
Syntax: ./lors_download -f <xnd_file_location> -o <file_name>
Example: ./lors_download -f gcf-2.5.tar.gz.xnd -o gcf-2.5.tar.gz
Note: .xnd file will be generated when you upload the file using lors_upload.
```

Basically you need to provide dlt's address for lbone server while executing the commands. DMS basically is responsible for averaging out load on all the depots.

Right now, only nodes that are reporting to UNIS will be available for download/upload.  In case you would like to add your custom depots to that list, please send an email to Amey (on dlt list) with the server ips and ports and I can add them to this setup.

### Monitoring:
Monitoring helps us to basically determine the load across various depots in nice and easy to view graphical format. This can be reached at [dlt.incntre.iu.edu/monitor](dlt.incntre.iu.edu/monitor) . So when you upload or download, you will see spike in traffic for the given node.
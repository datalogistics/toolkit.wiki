# Earth Observation Depot Network Demonstration
The [Earth Observation Depot Network](http://tvdlnet4.sfasu.edu/glovis) (EODN) Demonstration website uses the DLT to implement a distributed cloud, open-content distribution system for Landsat8 data.  The site is based on a modified copy of the [USGS Global Visualization Viewer](http://glovis.usgs.gov/) (GloVis) and provides access to a limited selection of Landsat8 OLI data for Texas, Wisconsin and Africa.  For access to all available Landsat8 data, please visit [USGS GloVIS](http://glovis.usgs.gov).
## GloVIS
The EODN Demo GloVIS instance has been modified to incorporate the Logistical Networking Distribution Network (LoDN) Download Tool.  Other than limited data holdings, EODN operates exactly similar to USGS GloVIS until you initiate a download by clicking the "Send to Cart" button in the left side panel.  Instructions for navigating the EODN demo are included in the application.  Keep in mind that only Landsat8 OLI data for selected areas are available through the demo site.  If you don't see imagery in the viewer panel, try clicking in Texas or Wisconsin in the locator map (upper left).
## LoRS View
The optional LoRS View application is enabled by enabling the "Display map viewer" check box.  LoRS View draws lines representing what is going on during the download process, reflecting depots and data streams as they used.  Keep in mind that in this demo implementation LoRS View may lag behind the actual download. Tabular indications of the same information is available by enable the scoreboard and threadlist in the LoDN download dialog box.
## LoDN Download Tool
After selecting scene or set of scenes, clicking the "Add to Cart" button in the left panel will launch the LoDN Download Client app with the input file already selected.  Browse to the desired output file location and click "Download" to begin the download.  You can modify the number of connections or threads used to complete the transfer, choose to close the dialog box after the download completes or display the map viewer (see below) using options in the LoDN Client window.
## Logistical Downloader (ln_donwload)
The Java donwload application is available as a stand alone application for Windows and OS X.  These applications can be used to download exnodes outside of a GloVis instance.  The ln_download executables are available [HERE](https://github.com/datalogistics/toolkit/wiki/Java-Client-Tools): 
## Notes
The EODN Demo application has been constructed with a single Java applet providing both ImgViewer (the map viewer) the LN Download (the download facility.)   This means that terminating the download application also terminates the map viewer.  Should this happen, please refresh the website to reload the java applet.



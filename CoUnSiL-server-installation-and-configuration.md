CoUnSiL Server:

-   is a complementary part of the CoUnSiL system which should run on dedicated or virtual server with enough of network and performance capacities. It consists of two main parts:
    -   **web client** - provides information about available server configuration and virtual rooms.
    -   **packet reflector** - it is a component of CoUniverse that is responsible for packet delivery among users. It emulates multicast on the application level in networks that does not support multicast directly.
-   serves as a distributor of video and audio streams among clients.
-   is based on the well-known principle of "virtual rooms". Clients connect to one of the available rooms on startup. Mutual communication among clients is possible whenever they are in the same virtual room.
-   is a linux application implemented in Java.
-   is based on CoUniverse and UltraGrid

Installation
----------------

### Baseline requirements on the server

-   Minimal HW configuration is available at [[System requirements]]
-   Public IP address of the network interface
-   Sugested linux operating system is [Ubuntu OS](https://ubuntu.com)

### Installation

1.  Download and install [Java](https://www.java.com/en/download/). For more information consult the official guidelinesat <https://www.java.com/en/download/help/download_options.xml>.
2.  Set the environment variable *JAVA_HOME* to the path where is Java installed (*export JAVA_HOME=path-to-java*). Alternatively, consult the installation with the documentation for the linux distribution of your choice.
3.  Download and install [UltraGrid](http://www.ultragrid.cz/installation-and-running/).
4. We recommend to install latest `ffmpeg` and `libavcodec`.
5.  Download ZIP archive [CoUnSiL server](https://www.sitola.cz/counsil/counsil-server.zip).
6.  Unpack the archive to the directory of your choice.
7.  Edit the configuration file **roomConfiguration.json** (see below)

-   Set the IP address of the server network interface
-   Set the server name; we recommend to set the name according to the DNS record for the server
-   Check out the paths to packet mirror (parameter "distributor path")
-   Setup virtual rooms; we recommend to made up to 5 virtual rooms at one server

1.  Run the server with command `/path/to/the/server/directory/start_server.sh`.

Note: If the server will run as a service, we recommend to add the above command as a service to be executed on startup of the operating system.

### Configuration file roomConfiguration.json

Konfiguration file is a plain text document in a JSON notation. It can be edited in arbitrary text editor of your choice.  Default [configuration file](https://github.com/Sitola/counsil/blob/master/counsilServer/roomConfiguration.json) has following structure:

       {
              "server name":"jmeno_serveru", 
               "web server port": 80,  
               "distributor path": "/home/sitola/counsil/ultragrid/bin/hd-rum-transcode", 
               "agc":"simple", 
               "comunication port":9701,
               "server ip":"147.251.36.2",
               "dummy compress":"libavcodec:codec=H.264:bitrate=1M",
               "dummy distributor compress": "",
               "rooms":[
                   {
                       "name":"example_room1"
                   },       
                   {
                       "name":"example_room2"
                   }
               ]
             }

**Deescription of parameters:**

-   **server name**: represents name of the computer where is the CoUnSiL server installed. It should be unique. We recommend to set the name according to the DNS record for the computer.
-   **comunication port**: TCP port for control communication between clients and the server. 
-   **web server port**: TCP port, where server provides information about its settings and virtual rooms available to clients. If the web server is set on the TCP:80, the server has to be run under the root privileges.
-   **distributor path**: the absolute path to the packet mirror, one of the tools provided within the UltraGrid package (hd-rum-transcode)
-   **server ip**: IP addres of the dedicated or virtual server where is the CoUnSiL server installed. It has to be public.
-   **rooms**: list of the virtual rooms available to CoUnSiL clients. Each room is identified by its **name**. The **name** has to be unique within the server installation. We recommend the notation according to the courses or physical rooms where is the lecture held.
-   **agc**: parameters for the CoUniverse, keep it "simple"
-   **dummy compress**: parameters for the video codec compression. Consult the documentation for [UltraGrid](https://www.ultragrid.cz) for more details about the compression formats and parameters.
-   **dummy distributor compress**: parameters for the video codec compression for redistribution. Default value is empty.

Note: CoUniverse tool that is used in the CoUnSiL allows to manage multi-party audio and video streams between connected clients. Intermediate nodes (CoUnSiL server, in our case) are capable of re-encoding of the video stream to different format or to change parameters of the video compression. These parameters are crucial for correct behavior of the szstem. Further information can be found in the [CoUniverse webpage](https://www.sitola.cz/CoUniverse/index.php/CoUniverse).

WARNING: It is necessary to maintain the notation structure of the configuration file. Whenever there will be mistakes 
(e.g., missing commas) the configuration file will not be parsed by the server. In this case, the server will not start.
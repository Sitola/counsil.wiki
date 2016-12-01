Configuration Options
---------------------

The configuration options are divided into three tabs:

-   Visualization - user interface options
-   Audio & Video - audio and video options
-   System options - options for the backend of the client

### Visualization - User interface options

-   **Language** - the application is localized in three languages: Czech, Slovak and English. The language alternation applies after the complete restart of the application.
-   **Window enlargemnent** - this option enables to change the parameter for the resize of the window of the student who has given the floor. Default option is 30 pixels.
-   **Raise hand color** - color of the frame that signalizes the student touched the raise hand button. Default color is red.
-   **Give the floor color** - same as above for the situation when the student has given the word by the teacher or the interpreter. Default color is cyan.

![firstrun02](./Soubory/firstrun02.png)

### Audio and Video settings

-   **Audio** - section for configuration of audio devices
    -   **Input device** - option for input audio device (microphone), available devices are in the select box
    -   **Output device** - option for output audio device (speakers), available devices are in the select box
-   **Display** - section for video rendering
    -   Display input - rendering engine: **gl** or **sdl**. The former one is preferred option. For further information, consult the UltraGrid documentation.
    -   Advanced settings - applies just for the SDL rendering; **nodecorate** option removes the window decoration around the windows of received video streams.
-   Camera - section for configuration of user's camera
    -   Camera - select box lists available camera devices; *testcard* is virtual device for the testing purposes
    -   Format - format of the color space. We recommend to let the default value for the selected camera.
    -   Resolution - camera resolution; we suggest 400x300 pixels for teachers, 640x480 pixels for interpreters and 320x200 pixels for students.
    -   Frame rate (fps) - camera frame rate; suggested minimal frame rate is 25.00 pps or 30.00 pps.
    -   Device setting is just the report of the selected parameters that are passed to the UltraGrid.
    -   **Test camera** button - dry-run of the UltraGrid with the selected parameters for camera device. If everything works, the window with the self-view is displayed.
-   **Presentation** - section for configuration of frame grabber device. The options are identical with the parameters for camera settings. This section is available only when the user role "teacher" is selected beforehand and requires frame grabber device.

![configuration-options-2b](./Soubory/configuration-options-2b.png)

### System options

System options tab contains the advanced parameters for client configuration. Without broader knowledge of the options we do not recommed users to alternate the settings.

![configuration-options-3b](./Soubory/configuration-options-3b.png)

-   **Client IP address** - IP address of the client, if not set automatically, you can find it in the Network settings of your operating system.
-   **Server** - configuration options for videoconferencing servers, here, you can add, modify or remove videoconferencing servers available for clients.
    -   IP addres - IP address of the videoconferencing server
    -   Server name - user-friendly name of the server
    -   Port - communication port for the basic information gathering (available rooms, etc.), default port is 80
    -   **Add** button - stores currently displayed parameters as a new server into the list of available servers.
    -   **Save changes** button- stores the changed configuration options for currently displayed server
    -   **Remove** button - removes currently displayed server from the list of available servers
-   Path to the UltraGrid - complete path to the UltraGrid application folder
-   Path to layouts - path to the folder with configuration files for default window layout (i.e., placement of the windows)
-   **Load UltraGrid** button - validates the path to the UltraGrid and checks the available rendering and audio options.

Advanced configuration for CoUnSiL client
-----------------------------------------

### Run client with the restricted role to student only

### Run client with alternative configuration file

Configuration files
-------------------

### Client configuration file

Client configuration file is located in the `configs/` directory. It is a plain text file in a JSON notation. All the values can be set up in the graphical user interface. We do not recommend to edit this file unless you know what you are doing.

- Language settings. Options are: **Czech**, **Slovak**, **English**

        "language":"English",

- Color signalizing the `raise hand` event. It is defined in the RGB format where each color can be represented by a number in range 0..255.

        "raise hand color":{  
           "red":255,
           "green":0,
           "blue":0
        },

- Color signalizing the situation when student is `given the floor`. It is defined in the RGB format where each color can be represented by a number in range 0..255.

        "talking color":{  
           "red":0,
           "green":255,
           "blue":255
        },

- IP address of the client. It should be public.

        "this ip":"147.251.0.1",

- Parameter **presentation** is true only for the role _teacher_. Otherwise is false

        "presentation":false,

- **Producer settings** are parameters for the camera device
        "producer settings":"avfoundation:device=0:mode=4:framerate=25",

- **Consumer settings** are parameters for the display device. It can be `gl` or `sdl`

        "consumer settings":"gl",

- **Audio consumer** contains parameters for the audio device used for sound reproduction. If empty, there will be no sound output.

        "audio consumer":"",

- **Audio producer** contains parameters for the input audio device (microphone). If empty, there will be no sound send from the client.

        "audio producer":"",

- Path to the UltraGrid binary file

        "ultragrid path":"/Users/Your/Path/To/Ultragrid/bin/uv",

- Path to the directory containing configuration files

        "layout path":"configs/layout",

- Path to the packet reflector. 
        "distributor path":"/Users/Your/Path/To/Ultragrid/bin/hd-rum-transcode",

- List of available servers displayed in the graphical user interface. Each server is defined by its **name**, **ip address** and communication **port**. The name
        "server ips":[  
           {  
              "port":"80",
              "ip":"147.251.36.2",
              "name":"server Teresias"
           }
        ],

- Parameter that defines the enlargement of the student's window when the student is given the word. The default value is 30 (pixels).
        "talking resizing":30
     
     
### Layout configuration file

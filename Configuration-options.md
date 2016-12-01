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

Configuration files
-------------------

[[Client configuration file]]

[[Layout configuration file]]
     

Advanced configuration for CoUnSiL client
-----------------------------------------

### Run client with alternative configuration file

When the application is run without any parameter it looks up the configuration file placed in the `configs/` directory. If the CoUnSiL client is installed to the `Program Files` or other system directory with restricted permissions, users might be unable to change configuration settings. In this case, we recommend to put the configuration file to an alternative location (e.g., to the user's home directory). In this case, it is necessary to add the path to the configuration file on startup of the CoUnSiL client as in the example below:

`CoUnSiL.exe C:\Path\to\the\configuration\file\clientConfig.json`

### Run client with the restricted role to Student only

If the client is installed on the computers for students (e.g., in classrooms) it might be a good option to restrict available user roles just to _Student_. 

You can do this by inserting special parameter to the client configuration file:

  "student only": true,

It is the only option that cannot be set in the graphical user interface (obviously) and need to be put into the configuration file manually.




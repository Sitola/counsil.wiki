# Client configuration file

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

- List of available servers displayed in the graphical user interface. Each server is defined by its **name**, **ip address** and communication **port**. The name can be arbitrary text.

        "server ips":[  
           {  
              "port":"80",
              "ip":"147.251.36.2",
              "name":"server Teresias"
           }
        ],

- Parameter that defines the enlargement of the student's window when the student is given the word. The default value is 30 (pixels).

        "talking resizing":30
---
title: Documentation
permalink: /Documentation/
---

Documentation
-------------

-   [CoUnSiL client installation](/CoUnSiL_client_installation "wikilink")
-   [First run](/First_run "wikilink")
-   [Application user interface](/Application_user_interface "wikilink")
-   [Configuration options](/Configuration_options "wikilink")

<!-- -->

-   [CoUnSiL server installation and configuration](/CoUnSiL_server_installation_and_configuration "wikilink")

Suggestions
-----------

### Tips & Tricks for the physical environment

We strongly recommend to focus on the physical environment.

-   **Ambient light in room**: framerate of web cameras is influenced by the light conditions in the environment. When the light intensity is low, webcameras lower the framerate. We recommend to turn on the lights. In the case of spotlights, be sure that they do not point directly to the camera.
-   **Sunlight and window orientation**: likewise the previous case, we recommend to avoid direct sunlight to the camera. We also recommend using window shading.
-   **Plain background behind the interpreter**: to ensure better readability of the sign language we recommend to put a plain background (e.g., projection screen or white wall0 behind the interpreter.
-   **Desktop background**: likewise the previous case, we recommend to set the plain background in windows desktop. It is also recommended to minimize desktop icons.
-   **External noise elimination**: when using speakerphones, be aware of reducing the noise coming from the external sources (noise from the street, corridors etc.). Speakerphones cannot focus on a single speaker, they capture the sound typically in 360 degrees. This can lead to reduced understanding of the recorded teachers speak.

### Suggested HW

-   Webcameras
    -   [Microsoft LifeCam Studio](https://www.microsoft.com/accessories/en-us/products/webcams/lifecam-studio/q2f-00013), [Logitech C920](http://www.logitech.com/en-roeu/product/hd-pro-webcam-c920)
-   Speakerphones (device that combine speaker with microphones)
    -   for interpreters (smaller range) - [Jabra Speak 410](http://www.jabra.com/business/speakerphones/jabra-speak-series/jabra-speak-410)
    -   to seminar rooms (can replace headsets for students either) - [ClearOne Chat 160](http://www.clearone.com/products_chat160)
-   Videoconferencing sets (combine microphones, speakers and camera)
    -   [Logitech Group](http://www.logitech.com/en-roeu/product/conferencecam-group)
-   Frame grabbers (for screen recording)
    -   [Epiphan Av.io](https://www.epiphan.com/products/avio-hd/)

#### Camera configuration

-   Connect USB webcamera and test the video quality
-   Light-up lights in the room. Low ambient light decreases frame rate of cameras.

#### Audio device configuration

-   Interpreter
    -   We recommend to use headset (headphones with microphone) or speakerphone with inbuilt audio echo cancellation and noise reduction (e.g., ClearOne Chat 50, ClearOne Chat 150).
-   Teacher
    -   We recommend to use videoconferencing set (e.g., Logitech CC3000e), or combination of speakerphone and webcamera

In both cases:

-   In configuration of audio devices in the operating system check out whether the audio device is set as default.

#### Suggestions for network configuration

To make the environment work properly, it is necessary to configure the network settings specifically.

##### Step 1. Communication ports

Following ports have to be opened for communication on all clients and server:

-   TCP 9701 - communication port CoUniverse
-   UDP 9702 - "ping" (keep-alive) for CoUniverse nodes (optional but suggested option),
-   UDP 5004-5100 for UltraGrid audio and video streams

Chceck out the configuration using [nmap](https://nmap.org/) or [portqry](https://www.microsoft.com/en-us/download/details.aspx?id=17148) (Windows only):

-   **nmap** command:

`nmap -p U:5004-5100,T:9701 `<IP address>

-   **portqry** pair of commands

`portqry -e 9701 -n `<IP address>` // TCP`
`portqry -r 5004:5100 -p UDP -n `<IP address>` // UDP`

-   The tools should report ports as LISTENING/NOT LISTENING. If the state will be FILTERED, it is necessary to reconfigure the firewall settings.

##### Step 2. Server reachability

Use ping tool to check whether the server is reachable. For example, testing server runs on the address: 147.251.36.2.

`ping `<IP address>

##### Step 3. Network bandwidth

The network bandwidth can be tested using [iperf](https://iperf.fr/) tool.

-   server-side iperf command

`iperf -s`

-   client-side iperf command

`iperf -c `<IP address of the server>

Download
--------

-   [Client for Windows](http://www.sitola.cz/counsil/CoUnSiL-1.5.exe)
-   [Client for OS Linux](http://www.sitola.cz/counsil/CoUnSiL-1.5.zip)
-   [Client for macOS](http://www.sitola.cz/counsil/CoUnSiL-1.5.dmg)

### Repository

Development repository is at [GitHubu](https://github.com/Sitola/counsil)
---
title: Application user interface
permalink: /Application_user_interface/
---

__TOC__

Main elements of the User Interface
-----------------------------------

-   Application menu
-   Windows with video streams
-   Special functions

### Application menu

Depending on the user role, application menu contains three or four buttons:

-   Raise the hand (students only)
-   Refresh - re-position windows to locations defined in the configuration file for layouts
-   Save layout - stores currently displayed windows into new configuration file
-   Exit - disconnects the client from the video conferencing session

[Soubor:Menu.png](/Soubor:Menu.png "wikilink")

### Windows with video streams

-   On startup and when new participants arrive into the virtual video conferencing room, windows are cascaded. A user can manipulate windows manually or use the **Refresh** button for the automatic layout.
-   User can move and resize freely all the windows with other participants and the presentation source
-   User can store alternate window layout into the new layout configuration file using **Save layout** button.

<!-- -->

-   Default resolution of windows
    -   Presentation - 1024x768 pixels
    -   Interpreter - 640x480 pixels
    -   Teacher - 400x300 pixels
    -   Student - 320x200 pixels, might be framed with red (student is asking for a word by clicking the button **Raise hand**) or cyan (student has given the floor). Colors can be altered in the Visualization panel of the Options.

### Special functions

#### Give the floor

-   -   Only the teacher or the interpreter can give the floor to students.
    -   The floor is given by clicking into the student's window
    -   Giving the floor is independent on the fact whether the student used raise the hand button or not
    -   Up to one student can be privileged with this function. While it happens, the window is enlarged according to the settings (see [Configuration options](/Configuration_options "wikilink")) and the window is framed with cyan color.

#### Store the window layout

-   -   Users can store the window layout using the **Save layout** button in the application menu.

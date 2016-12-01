Configuration file, that includes window layout is stored in the directory `configs/layouts/`. The installation package contains example configuration file with multiple layout definitions for all user roles.

The structure of the configuration file is rather simple. There is a list of available layout definitions and default position of the application menu. This is defined by '''x''' and '''y''' parameters. Values are in pixels. Position [x=0, y=0] is in the top-left corner of the screen. The structure of the file is following:

     {  
        "layouts" : [
            {
              Layout definition 1
            },
            . . . 
             {
               Layout definition N
            }
        ],       
        "startingMenu" : {
            "x" : "0",
            "y" : "0"
        }
     }

## Layout definition

Layout definition has three parts:
* **conditions**: list of conditions that has to be met in order to layout be applied
* **windows**: window positions according to their type/role:
 * _presentation_ - computer screen
 * _interpreter_ - window of an interpreter
 * _teacher_ - window of a teacher
 * _student_ - student windows
* **menu**: position of the menu for given layout

Sample layout definition:

        {
            "conditions":[
                {"role":"presentation", "count":"1"},
                {"role":"student", "less":"5"},
                {"my role":"student"}
            ],
            "windows":{
                "presentation": [
                    {"x": "0", "y": "0", "width": "1024", "height": "768"}
                ],
                "interpreter": [
                    {"x": "1024", "y": "50", "width": "640", "height": "480"}
                ],
                "teacher": [
                    {"x": "1", "y": "769", "width": "428", "height": "321"}
                ],
                "student":[
                    {"x": "1024", "y": "530", "width": "400", "height": "275"},
                    {"x": "1024", "y": "805", "width": "400", "height": "275"},
                    {"x": "1424", "y": "530", "width": "400", "height": "275"},
                    {"x": "1424", "y": "805", "width": "400", "height": "275"}
                ]
            },
            "menu":{
                "x":"1025",
                "y":"0"
            }
        },

## Conditions

There are three basic conditions in the list:
* presentation presence - either `{"role":"presentation", "count":"1"}` when there is the presentation source present or `{"role":"presentation", "count":"0"}`when there is none
* number of connected students that influence the layout and placement of the windows. For instance, if there is a lower number of students, we can increase window sizes and vice versa.
 * Example 1: `{"role":"student", "less":"5"}` is valid whenever the number of connected students is less than 5
 * Example 2: `{"role":"student", "more":"4"}` is valid whenever the number of connected students is 5 or more
* for which role is the layout applicable. Possible options are:
 * `{"my role":"student"}`
 * `{"my role":"teacher"}`
 * `{"my role":"interpreter"}`

Conditions are enclosed in curly brackets (`{` and `}`) and separated by commas (,).

            "conditions":[
                {"role":"presentation", "count":"1"},
                {"role":"student", "less":"5"},
                {"my role":"student"}
            ],

### Window placement

Definition of the windows placement includes four parameters, all in pixels:
* '''x''' - horizontal position of top-left window corner,
* '''y''' - vertical position of top-left window corner,
* '''width''' - window width,
* '''height''' - window height.

Example
        {"x": "1424", "y": "805", "width": "400", "height": "275"}

For roles _teacher_, _interpreter_ and _presentation_ there must be up to one definition. For role _student_, it is possible to specify multiple definitions.
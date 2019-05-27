## Main Sass File
All sass partials and modules are collected together in the app.scss file which is found in the src/scss folder. This file is compiled and minified to the src/assets/css folder to a file called app.min.css.

## Structure
Inside the sass directory, other than the main app.scss file, there are 2 folders for modules and partials.

In the modules folder, the main variables can be found for usage throughout the system, such as colours, font styles & weights and mixins.
* The name for each colour chosen is based on the specific colour name for ease of use
* All fonts and font sizes/weights should be loaded from _fonts.scss
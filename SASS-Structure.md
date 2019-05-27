## Main Sass File
All sass partials and modules are collected together in the app.scss file which is found in the src/scss folder. This file is compiled and minified to the src/assets/css folder to a file called app.min.css.

## Structure
Inside the sass directory, other than the main app.scss file, there are 2 folders for modules and partials.

### Reset
[Normalize CSS ](https://necolas.github.io/normalize.css/) was used to create a uniform foundation to build up on.

### Modules
In the modules folder, the main variables can be found for usage throughout the system, such as colours, font styles & weights and mixins.
* The name for each colour chosen is based on the specific colour name for ease of use
* All fonts and font sizes/weights should be loaded from _fonts.scss

### Partials
The partials folder contains most of the core code that will be compiled into CSS. The main style used to code was SMACSS.
* main.scss - General base styles that don't fit in in other component files.
* utilities.scss - Small useful classes that can be used independently throughout the system.
* layout.scss - Main flexbox grid and column structure.
* navbar.scss - Themes and layout for the main bar holding navigation content/links (Header/Footer)
* nav.scss - Elements contained in each navbar. From the logo or title text to buttons and links
* table.scss - Table row, column and header layout and themes
* forms.scss - Form block structure and input types/styles
* button.scss - Button sizes and themes
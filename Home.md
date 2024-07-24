# Carrot Framework for Web Apps

Carrot Framework is a tool designed to support various functions for web applications.

# Introduction

Carrot-Framework-Web is a web application JavaScript support tool designed to enhance the development process by providing a variety of utility functions

`Carrot.js` is the main file of this framework. It initializes the framework and provides global access to its functionalities.

# Installation 
Clone the project into your project and pay attention to the path, you should not change the structure or name of the Carrot-Framework-Web folder

`<script src="Carrot-Framework-Web/Carrot.js"></script>`

# Global Variable
```javascript
$(document).ready(function(){
    cr.onLoad();
});
```

# Method
Here is a list of key methods that can be quickly integrated into your web building process
- Programming support
  - [loadJs](Dev#loadjs)
  - [arg](Dev#arg)
  - [goto](Dev#go_to)
  - [top](Dev#top)
  - [paste](Dev#paste)
  - [copy](Dev#copy)
  - [limitItem](Dev#limitItem)
  - [shuffle](Dev#shuffle)
  - [random](Dev#get_random)
  - [download](Dev#download)
  - [sortKeys](Dev#sortKeys)
  - [setVer](Dev#setVer)
  - [containsHTMLTags](Dev#containsHTMLTags)
  - [msg](Dev#msg)
- Methods of interaction interface with user
	- [add_btn_top](UI#add_btn_top)
	- [share](UI#share)
	- [showSearch](UI#showSearch)
	- [show_youtube](UI#show_youtube)
- The method used to process and display data
	- [icon](CR-Data#icon)
	- [convertISOToLocalDatetime](CR-Data#convertISOToLocalDatetime)
	- [convertLocalDatetimeToISO](CR-Data#convertLocalDatetimeToISO)
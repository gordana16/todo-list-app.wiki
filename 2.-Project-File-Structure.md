![project tree](https://github.com/gordana16/todo-list-app/blob/master/images/tree.png)

**index.html** - specifies all js and css files needed to launch todo list application 

### js
* **app.js** -  application entry point. It initializes application with its database, its controller, etc ... In this file is also triggered update of the view upon each url change.
* **controller.js** - it takes a model and view and acts as the controller between the two of them. 
* **model.js** - manages a local storage and main app functionality such as adding, updating and removing task from the todo list. 
* **view.js** - takes care that data passed from model.js is displayed in browser using the template defined in template.js.
* **store.js** - data is stored using browser local storage
* **template.js** - HTML code is handled in the template.js file. Keys passed from view.js are mapped to termplate data.
* **helpers.js** -  a bunch of helper methods for querying the selectors and encapsulating the DOM 

### test
* **ControllerSpec.js** - contains test suites and specs.
* **SpecRunner.html** - HTML file that puts all your source and spec files together, runs them in a browser using that browser's JavaScript engine, and returns a page that shows you how many/which of your tests passed and failed. 

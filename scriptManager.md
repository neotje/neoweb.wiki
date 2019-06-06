# scriptManager.js
This script can load and unload other scripts.
It also automatically loads all the base script, lib scripts and some stylesheets.

* ### `function` loadOptScript
  load optional scripts async.
  Arguments:
  * `string` **script** _name of the optional script_
  * `function` **callback**
* ### `function` syncLoadOptScript
  load optional scripts sync.
  Arguments:
  * `string` **script** _name of the optional script_
* ### `function` loadStyleSheet
  load a css stylesheet.
  Arguments:
  * `string` **url** _url to the css stylesheet_
* ### `function` reload
  reload/load script that are automatically loaded. This function will also check for a local config.json to load scripts and stylesheets defined in that json file.
  calls `var` **onload** after completion.
* ### `var` onload
  is called when script are done loading
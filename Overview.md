# Chrome Extensions
Chrome extensions are the perfect way to address crappiness of website interfaces out of your control (provided that users are using Chrome or a browser compatible with Chrome extensions). 
Chrome extensions have more power than described here, but the following explanation pertains to the portion used by this project. This project uses (a) page specific code injection (b) chrome storage. The benefit of using the chrome storage api is that data is available across computers (as opposed to the local storage api). 

## A Chrome extension can be created simply with:
 * A collection of .js files
 * a manifest.json file which pairs js files with URLs and injects the js code into matching pages.
    * you can specify if the code should be injected prior to or after page load.  Injecting prior to is important when trying to prevent actions such as pop ups which sometimes occur immediately upon page load. Otherwise, you might as well let the page load first (the default)
    * the manifest also contains boring info like version number, author, description, etc.  
## Design
We would of course never write js, but prefer to compile from typescript.
The main difficulties in a project such as this include:
 * reverse engineering user sessions
 * web page parsing while avoiding fragility
 

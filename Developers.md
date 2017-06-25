# For Developers (contributors and people who want to hook into the system)
*note*: These definitions set only the minimum, anything you build can always add on top of this (such as adding additional metadata)
## Save directory definitions
### manifest.json
Describes the save file, has properties:
* name - *the name of the save*
* version - *the version of the save*
### BasePage.html
The base page for each template, if left out the program will pull from the ridiculously ugly default BasePage.html defined in the package. Kangrat does direct string replacements, and all BasePages must have these strings in order to work correctly:
* `<!--KANGRAT_ROOT-->` - *the place where all the web components will be added, usually put this in the `<body>` tag*
* `<!--KANGRAT_IMPORT-->` - *the place where all the `<script>` and `<link>` tags will be added to import webcomponents, usually put in the `<head>` tag*
* `[/*KANGRAT_BINDINGS*/]` - *the place where the data parsing will occur, usually put inside an AJAX callback in order to parse the new data*

Also, in order to set up a page with an initial data set, use the query string parameter `KangratData` set to the URL of the data file
### /schema/
The directory that all schemas are stored. Each schema must be saved as `<schema name>.json`. Each schema is a JSON array of fields. Fields have the properties:
* name - *the name of the field*
* type - *the type of the field, valid types are 'string', 'number', 'json', 'html', 'image', 'audio', 'video', 'color', 'date', 'file'; arrays can be defined as `[<type name>]`*
### /data/
The directory that all the data is stored. Each data plugs in the actual values for the fields defined in a schema. Data is stored as JSON files in `data/<schema name>/<data name>.json`. ***MAKE SURE EACH DATA FILE CONTAINS ALL THE FIELDS DEFINED IN THE SCHEMA (safety check doesn't check the data files because that would take too much time)***

data files are stored like:
```json
{
  "<field name>": "<value>"
}
```
### /elements/
The directory where all the web components are stored. It is suggested to use a `.bowerrc` to force bower to use the elements directory rather than `bower_components`. Web components are expected to be stored in 1 directory deep (i.e.  `elements/google-youtube/google-youtube.html`) In the root of each web component folder to be used is a `nodeblogmanifest.json` which is defined with these properties
* elementTag - *the tag name of the element*
* href - *the relative location of the file to import in relation to the location of the manifest*
* importType - *the type of the import, must be `script` to insert a `<script>` tag for libraries like x-tag, or `html`to insert an HTML import for libraries like Polymer
* properties - *a JSON object defining available properties of the element in the form:*
```json
{
  "<property name>": "<property type>"
}
```
***Property types follow the same rules as field types***
### /templates/
The directory were templates are defined. Templates must be named as `<schema name>.json`. Each template file is a JSON array of Page Elements. Each PE has the following properties:
* elementTag - *the tag name of the element to insert*
* bindings - *a JSON array of binding objects, each binding object has the form of:*
```json
{
  "<property name>": "<field name>"
}
```
***where property name is defined in a nodeblogmanifest.json and field name is defined in a schema***
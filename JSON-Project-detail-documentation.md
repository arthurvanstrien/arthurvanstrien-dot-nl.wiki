## Project-detail Page

This page displays information about a single project. 


## Custom Javascript documentation:

This page has a Javascript file: project-detail.js. It contains the following functions:

### Load (langFile, project)
* Type: public.
* Short description: This function is called when the project-detail page is loaded to handle additional data not handled by the common functions.
* Special: Checks if the given project contains a project object, otherwise calls a function that retrieves the language file from the server and gets the project data from that.

**Parameters:**
* langFile: (Required) The language file that belongs to this page. The previous common function forwards this file to every function called afterwards, in this case, the data from the file is not used.
* project: (Optional) An object that contains the data of the project that needs to be loaded. When the project object is left empty the project data is retrieved from the server with help from the project ID in the URL. The project object should be provided when possible, this prevents the code from searching for the project on the list. However when a visitor loads the website with this URL from the start the website flow could not provide the project object, in this case, the project is searched in the list.

### getProjectFromList (langFile, projectId)
* Type: private.
* Short description: This function returns a project object found in a list of projects that matches the given projectId.
* Special: displays error message when the project with the given ID is not found.

**Parameters:**
* langFile: (Required) The language file that contains a list of projects in JSON format.
* projectId: (Required) The ID of the project that this function is going to search for in this list.

### getProjectsList ()
* Type: private.
* Short description: gets the JSON file with the list of projects from the server and the project ID from the URL. Calls a common function to display the field data. Also gives the common function the name of a function to call when done.
* Special: displays an error message when the additional parameter, containing the project ID, is not present in the URL.

**Parameters:**
* This function has no parameters.

### displayProjectDetail (langFile, projectId, project)
* Type: public.
* Short description: Displays the data from a project.
* Special: If the project object is not given, a function is called to get the project object from the langFile.

**Parameters:**
* langFile: (Required) A JSON language file that contains the list of projects.
* projectId: (Required) The ID of the project that needs to be displayed.
* project: (Optional) An object that contains the project data, if provided a function that searches for the project in the list of projects does not have to be called.

### changeLanguage (langFile)
* Type: public.
* Short description; this function changes the language on the project-detail page that is custom and could not be handled by the common change language function.
* Special: this function is set in a variable under the page settings in the common JS file and called from the change language function.

**Parameters:**
* langFile: A language file that contains the projects list.


## JSON Fields documentation:

* tabTitle: the text that is displayed in the browser bar.
* title: the page title that is displayed below the menu.

This JSON file doesn't have more fields. The other data that is displayed on this page come from the projectsList.json file. See the documentation from that file for more information.


### Raw JSON example:

```json
{
	"tabTitle": {
		"nl": "Project",
		"en": "Project"
	},
	"title": {
		"nl": "Project",
		"en": "Project"
	}
}
```
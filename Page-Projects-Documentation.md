## Projects Page

This page displays a list of projects that I made or that I worked on.


## Custom Javascript documentation:

### Load (langFile)
* Type: Public.
* Short description: This function is called when the projects page is loaded and displays and handles the custom JSON data from the projects-list file.
* Special: None.

**Parameters**
* langFile: (Required) The langFile that contains the projectsList and needs to be displayed on the projects page.

### gotoProjectDetail (projectCounter)
* Type: Public.
* Short description: This function handles the click on a project and calls the right functions to change the page to the project-detail page that displays the clicked project in more detail.
* Special: None.

**Parameters**
* projectCounter: (Required) The position in the projects array that the project that was clicked has.

### changeLanguage (langFile)
* Type: Public.
* Short Description: This function handles changing the languages on the custom JSON parts that are displayed on the projects page.
* Special: This function is set in the page settings and called from the common change language function.

**Parameters**
* langFile (Required) The language file where the projects list and other custom JSON data can be found that needs to be changed on this page.


## JSON Fields documentation:

* tabTitle: the text that is displayed in the browser bar.
* title: the page title that is displayed below the menu.
* fields: An array of field objects, the field objects contain content data for HTML elements already present in the HTML file of the home page. For more information about the field array, see the common JSON explanation page.


### Raw JSON example:

```json
{
	"tabTitle": {
		"nl": "Projecten",
		"en": "Projects"
	},
	"title": {
		"nl": "Projecten",
		"en": "Projects"
	},
	"fields": [
		{
			"name": "lang_paragraph-1",
			"nl": "Wat text in het Nederlands.",
			"en": "Some text in English."
		}
	]
}
```
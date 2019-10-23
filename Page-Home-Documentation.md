## Home Page

This page is the starting place of the website. It has an introduction and menu items to guide visitors to other places of the website.


## Custom Javascript documentation:

This page has no custom javascript functions or files.


## JSON Fields documentation:

* tabTitle: the text that is displayed in the browser bar.
* title: the page title that is displayed below the menu.
* fields: An array of field objects, the field objects contain content data for HTML elements already present in the HTML file of the home page. For more information about the field array, see the common JSON explanation page.


### Raw JSON example:

```json
{
	"tabTitle": {
		"nl": "Home",
		"en": "Home"
	},
	"title": {
		"nl": "Hoofdpagina",
		"en": "Main Page"
	},
	"fields": [
		{
			"name": "lang_homeMenuProjects",
			"nl": "De content van het HTML element in het Nederlands.",
			"en": "The content of the HTML element in English."
		}
	]
}
```
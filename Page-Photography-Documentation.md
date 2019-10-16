## Photography Page

This page displays my photography hobby. 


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
		"nl": "Fotografie",
		"en": "Photography"
	},
	"title": {
		"nl": "Fotografie",
		"en": "Photography"
	},
	"fields": [
		{
			"name": "lang_title-edit",
			"nl": "Foto's Bewerken",
			"en": "Edititing Photographs"
		}
	],
	"content": [
		{
			"type": "paragraph",
			"class": "",
			"onClick": "",
			"nl": "Een tekst in het Nederlands.",
			"en": "Some text in English"
		}
	]
}
```
This page is currently under construction.

## Engineer-Tech Page

This page has multiple subpages and displays content about engineering and technology as in the broadest way possible.


## JSON Fields documentation:

* tabTitle: the text that is displayed in the browser bar.
* title: the page title that is displayed below the menu.
* content: an array of content objects that contain:
* - type: the type of content what the javascript function renders, see the common JS documentation for more information.
* - class: [optional] The name of the class that is used to style this element, located in a CSS file.
* - onClick: [optional] The name of a javascript function that can optionally be called when the element is clicked.
* - nl/en/etc: The value of this element in the field that corresponds with the language, example: nl --> the value in Dutch. See common JS documentation for more about the language system.


## Raw JSON example:

```json
{
	"tabTitle": {
		"nl": "Informatica & Techniek",
		"en": "Technology & Engineering"
	},
	"title": {
		"nl": "Informatica & Techniek",
		"en": "Technology & Engineering"
	},
	"content": [
		{
			"type": "paragraph",
			"class": "",
			"onClick": "",
			"nl": "wat tekst",
			"en": "some text"
		}
	]
}
```
## Aboutme Page

This page tells a story about me and displays contact information.


## Custom Javascript documentation:

This page has no custom javascript functions or files.


## JSON Fields documentation:

* tabTitle: the text that is displayed in the browser bar.
* title: the page title that is displayed below the menu.
* content: an array of content objects, more information about the objects that can be used see the common JSON structure page on this wiki.


### Raw JSON example:

```json
{
	"tabTitle": {
		"nl": "Persoonlijk",
		"en": "About me"
	},
	"title": {
		"nl": "Persoonlijk",
		"en": "About me"
	},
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
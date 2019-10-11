## Gallery Page

This page displays a selection of pictures photographed by me that I am proud of.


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
		"nl": "Afbeeldingen Galerij",
		"en": "Gallery"
	},
	"title": {
		"nl": "Afbeeldingen Galerij",
		"en": "Gallery"
	},
	"content": [
		{
			"type": "paragraph",
			"class": "",
			"onClick": "",
			"nl": "Een tekst in het Nederlands.",
			"en": "Some text in English"
		},
		{
			"type": "image",
			"class": "shared-content-pictureHalfLeft",
			"onClick": "",
			"path": "pic_gallery/DSCF1721.jpg"
		}
	]
}
```
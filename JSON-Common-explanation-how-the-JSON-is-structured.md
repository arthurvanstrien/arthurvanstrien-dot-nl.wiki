## Standard page JSON file layout:

Every page that is added to the website must have its own JSON file. That JSON file can contain whatever JSON data you like, however, tho fields are mandatory and two other fields optional but commonly used:
* tabTitle: [mandatory] The text that is displayed in the tab of the browser.
* title: [mandatory] The text that is displayed in the page title below the menu.
* fields: [optional] An array of objects that are automatically displayed in the document by a javascript function when the file is loaded. For more information, read the chapter about this below.
* content: [optional] An array of objects that are automatically generated to HTML by a javascript function when the file is loaded. For more information, read the chapter about this below.

Please start every page-specific JSON file in this order to keep the JSON files readable. If more JSON data is added to the file, put this below the content field. The tabTitle and title fields are mandatory so the data is changed on the page when the page is changed. If the tabTitle and title fields are not provided the code won't give an error, it just does'nt do anything and the tabTitle and title from the previous page stay visible to the user.

For non-page-specific, shared or additional JSON files:
No fields are mandatory. Using the tabTitle and title fields is not recommended, these fields should be handled by the page-specific JSON file. When your file contains data that has to be put into existing HTML elements, you could put the data in the fields array and pass the additional file to the displayContent function in the common JS. When your file contains data that needs to be rendered in HTML elements, you could put the data into a content array. If you pass the file in the generateAndDisplayContent function, the HTML will be generated for you. Note that if you use both the fields and content arrays you don't have to pass the file to both functions, the generateAndDisplayContent function does both, hence the name.



## Language System:

The website can be displayed in multiple languages, therefore the value of every element needs to be in multiple languages. The standard JSON content structure does always require the fields to be in multiple languages, but more about that below. The custom JSON fields, also explained in more detail below, do allow you to choose if the field is in multiple languages or not.

When a field is in multiple languages, the field must be passed to the getFieldLanguageFunction in the common.js before being added to the document. The getFieldLanguageFunction gets the value from the field that corresponds with the language that is currently active on the website and returns that value. Because of this structure, adding more languages is as simple as adding a button to select that language, adding the new language values to the JSON fields and a check for that language in the getFieldLanguageFunction.



## Standard JSON content structure:

Adding content must be easy, therefore I created a structure that adds content to the page without having to add HTML code yourself (for adding custom HTML code, see custom Fields below). The logic is very simple: the JSON is structured in an array of objects called content. When a page is loaded the JSON file is requested from the server and passed to a function that makes HTML code from every object in that array. After this, the HTML code is added to the document by appending it after an element with a given ID. 

To make HTML from an object, the code needs to know what kind of HTML elements need to be wrapped around the content. The object has a field called 'type' that can be the following values:
* div-parent: this element is an array of content objects. The code will automatically render the objects within.
* span-parent: this element is an array of content objects. The code will automatically render the objects within.
* div: the value from this element will be wrapped in div tags. This element must contain their value in multiple languages.
* span: the value from this element will be wrapped in span tags. This element must contain their value in multiple languages.
* paragraph: the value from this element will be wrapped in p tags. This element must contain their value in multiple languages.
* image: the value from this element will be put in an image tag. The value from this element should contain the file path and filename with the file extension. This element has its value in a field named 'path' instead of language fields.
* header1: the value from this element will be wrapped in h1 tags. This element must contain their value in multiple languages.
* header2: the value from this element will be wrapped in h2 tags. This element must contain their value in multiple languages.
* header3: the value from this element will be wrapped in h3 tags. This element must contain their value in multiple languages.
* listItem: the value from this item will be wrapped in p tags. It displays differently from a normal paragraph because it visually more indented, making it appear as a minimalistic list item.
* table: the value from this item will be put in table elements. This item can be used to make data comparison sheets. But when the header data is kept empty this element is also very suitable for displaying a small list like contact information.
* youtubeVideo: the value from this item will be put in an embedded youtube video Iframe. At default, the video will take up half the page on the left side. When a second video is placed next to it, the second video will position itself next to the first video on the right side.

### Styling elements from the content array:

Every element in the content array has a default style. If the default style does not meet the wished results, a custom style can be added. This can be done is by putting the class name from the style sheet in the class value from the project object. The class name can be a custom class placed in any of the active CSS files. However, other pre-defined classes are available for some elements.

Picture pre-defined classes:

* shared-content-pictureWide
A picture that spreads the whole width of the inner body.
* shared-content-pictureHalfLeft
A picture half the width of the inner body that positions itself to the left side.
* shared-content-pictureHalfRight
A picture half the width of the inner body that positions itself to the right side.
* shared-content-pictureHalfLeftWrap
A picture half the width of the inner body that positions itself to the left side. Different from the halfLeft is that the text wraps around this image.
* shared-content-pictureHalfRightWrap
A picture half the width of the inner body that positions itself to the right side. Different from the halfRight is that the text wraps around this image.
* shared-content-pictureThirdLeftWrap
A picture a third of the width from the inner body that positions itself to the left side. Different from the thirdLeft is that the text wraps around this image.
* shared-content-pictureThirdRightWrap
A picture a third of the width from the inner body that positions itself to the right side. Different from the thirdRight is that the text wraps around this image.

### JSON examples for the standard content structure:

* div-parent:
```json
{
   "type":"div-parent",
   "class":"optional: name of the class used to style this element here",
   "onClick":"optional: call to the function that is called when the element is clicked here",
   "content":[
      {
         "This is an array of content objects. ADD standard content structure objects here."
      }
   ]
}
```  
  
* span-parent:
```json
{
	"type": "span-parent",
	"class": "optional: name of the class used to style this element here",
	"onClick": "optional: call to the function that is called when the element is clicked here",
	"content": [
		{
			"This is an array of content objects. ADD standard content structure objects here."
		}
	]
}
```

* div:
```json
{
	"type": "div",
	"class": "optional: name of the class used to style this element here",
	"onClick": "optional: call to the function that is called when the element is clicked here",
	"nl": "Wat tekst in het Nederlands.",
	"en": "Some text in English."
}
```

* span:
```json
{
	"type": "span",
	"class": "optional: name of the class used to style this element here",
	"onClick": "optional: call to the function that is called when the element is clicked here",
	"nl": "Wat tekst in het Nederlands.",
	"en": "Some text in English."
}
```

* paragraph:
```json
{
	"type": "paragraph",
	"class": "optional: name of the class used to style this element here",
	"onClick": "optional: call to the function that is called when the element is clicked here",
	"nl": "Wat tekst in het Nederlands.",
	"en": "Some text in English."
}
```

* image:
```json
{
	"type": "paragraph",
	"class": "optional: name of the class used to style this element here",
	"onClick": "optional: call to the function that is called when the element is clicked here",
	"path": "Path to image"
}
```

* header1:
```json
{
	"type": "header1",
	"class": "optional: name of the class used to style this element here",
	"onClick": "optional: call to the function that is called when the element is clicked here",
	"nl": "Titel",
	"en": "Title"
}
```

* header2:
```json
{
	"type": "header2",
	"class": "optional: name of the class used to style this element here",
	"onClick": "optional: call to the function that is called when the element is clicked here",
	"nl": "Titel",
	"en": "Title"
}
```

* header3:
```json
{
	"type": "header3",
	"class": "optional: name of the class used to style this element here",
	"onClick": "optional: call to the function that is called when the element is clicked here",
	"nl": "Titel",
	"en": "Title"
}
```

* listItem:
```json
{
	"type": "listItem",
	"class": "optional: name of the class used to style this element here",
	"onClick": "optional: call to the function that is called when the element is clicked here",
	"nl": "Wat tekst in het Nederlands.",
	"en": "Some text in English."
}
```

* table:
```json
{
	"type": "table",
	"class": "",
	"onClick": "",
	"rowHeaders": [
		{
			"nl": "Naam",
			"en": "Name"
		},
		{
			"nl": "Waarde",
			"en": "Value"
		}
	],
	"rowData": [
		[
			{
				"nl": "E-mail:",
				"en": "Email:"
			},
			{
				"nl": "arthur@arthurvanstrien.nl",
				"en": "arthur@arthurvanstrien.nl"
			}
					
		],
		[
			{
				"nl": "Linkedin:",
				"en": "Linkedin:"
			},
			{
				"nl": "https://www.linkedin.com/in/arthur-van-strien-2b7a06158/",
				"en": "https://www.linkedin.com/in/arthur-van-strien-2b7a06158/"
			}
		]
	]
}
```
The example above is a table with actual data. The rowHeaders and rowData arrays can be extended with more objects making the table bigger with more data. In this case, the data are my contact details and when the example rowHeader data would be left blank, the contact details would make a clean appearance. This makes a good example that the table can be used for more than just presenting data from excel sheets.

* youtubeVideo:
```json
{
	"type": "youtubeVideo",
	"id": "optional: name of the ID, not class for technical reason, used to style this element here",
	"videoId": "The ID from the video, NOT the whole URL. The ID can be found in the URL behind v= at the end of the URL. For example: 92P-BQc-V2M"
},



## JSON Field structure:

The JSON fields array has objects with a name field and fields with the data where the field name corresponds with the language the data belongs to. The name field contains the ID that the HTML element, already present in an HTML file, where the data needs to be displayed has. The javascript code simple loops through the list of objects in the fields array and displays the data in the corresponding HTML element.

Example of the fields array with an field object:

```json
"fields": [
	{
		"name": "lang_paragraph-1",
		"nl": "wat data in het Nederlands",
		"en": "some data in English"
	}	
]
```

The data from the object above will be placed inside an HTML element with the id: 'lang_paragraph-1'.



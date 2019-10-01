
*this documentation is a work in progress*


## Language System:

The website can be displayed in multiple languages, therefore the value of every element needs to be in multiple languages. First I have to note that it is not mandatory to display a field in multiple languages. The standard JSON content structure does require the fields to be in multiple languages, but more about that below. The custom JSON fields, also explained in more detail below, do allow you to choose if the field is in multiple languages or not.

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

### JSON examples for the standard content structure:




## JSON Field structure:





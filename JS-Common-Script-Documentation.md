## JS Common script documentation

This documentation describes the common Javascript and Jquery function used on the website. The functions are located in the common.js file.


## Javascript functions documentation:

### firstload ()
* Type: public.
* Short description: This function is called when the page is loaded and sets default values and checks what page should be loaded.
* Special: Is called from the document ready() function.

**Parameters:**
* This function has no parameters.

### getJSONFile (jsonFileName, funcToCall, funcToCallOptionalParam, optionalFuncToCall, optionalFuncToCallOptionalParam)
* Type: Public.
* Short description: This function gets a JSON language file from the server and passes that to a given function and optionally to another function.
* Special: displays and error message when loading the JSON failed.

**Parameters:**
* jsonFileName: (Required) The name of the file that needs to be loaded, without the file extension.
* funcToCall: (Required) The function that needs to be called when the JSON file is loaded. Note the function called must accept the JSON langFile parameter that is passed to it.
* funcToCallOptionalParam: (Optional) An optional parameter that can be used to pass any data through the getJSONFile function to the functToCall function.
* optionalFuncToCall: (Optional) An optional function that is also called when the JSON file is loaded. Note that this function also must accept the JSON langFile parameter that is passed to it just as the funcToCall.
* optionalFuncToCallOptionalParam: (Optional) An optional parameter that is passed to the optional function that when provided is called when the JSON is loaded. This parameter can be used to pass any data through the getJSONFile function to the optionalFuncToCall.

### ChangePage (newPage, additionalURLParam, additionalData)
* Type: public.
* Short description: A function that changes the website page.
* Special: Sets a list of settings for every page that is loaded.

**Parameters:**
* newPage: (Required) The name of the page, in plain text that needs to be loaded.
* additionalURLParam: (Required for some pages) Some pages require additional data to put in the URL parameter. For example the ID of a project.
* additionalData: (Optional) To make the website more efficient some pages can accept additional data so when that page is displayed it does not have to be loaded from JSON files from the server. The pages that accept this data must, however, check if the additional data is there and is valid and may not assume it is there.

### loadPageContent (file, idToAppendContentTo, optionalSuccesFunc, optionalSuccesFuncData)
* Type: Private.
* Short description: This function handles the JSON file load for a page and sets some parameters in a default way for page loading.
* Special: none.

**Parameters:**
* file: (Required) the name of the JSON file that belongs to the page. Without .json file extension.
* idToAppendContentTo: (Required for JSON files with content array) The ID of the element in the HTML where the function that renders the HTML elements from the array can insert them in the document.
* optionalSuccesFunc: (Optional) An optional function to call when the JSON file is loaded. Note that the function must accept the langFile parameter.
* optionalSuccesFuncData: (Optional) An optional parameter that can be used to pass data to the optionalSuccesFunc.

### generateAndDisplayContent (langFile, idToAppendContentTo)
* Type: Private.
* Short description: This function gets the field and content array (if the JSON file contains them) from the JSON file and generates and displays the content on the page.
* Special: All standard JSON fields are optional in the JSON file, this to make the JSON file more flexible.

**Parameters:**
* langFile: (Required) The language file that needs to be generated and displayed.
* idToAppendTo: (Required for JSON files with a content array) The ID where the content array content needs to be rendered below.

###  ()
* Type:
* Short description:
* Special:

**Parameters:**
*




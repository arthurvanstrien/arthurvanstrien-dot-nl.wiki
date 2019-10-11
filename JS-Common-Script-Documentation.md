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

### getHTMLELement (content, elemCounter)
* Type: Public.
* Short description: This function changes a content object from the content array to an HTML element that can be displayed on the page.
* Special: Returns an HTML element.

**Parameters:**
* content: (Required) the Content object that needs to be turned into an HTML element.
* elemCounter: (Required) the Counter in the object Array, in case of nested elements, this counter is adapted.

### getNestedElements (content, elemId)
* Type: Private.
* Short description: This function loops the list of elements found in a nested content object and gets an HTML element for it.
* Special: This function is part of a nested loop, if the elements in an content object contain elements that are nested to this function will be called in every level to make HTML elements.

**Parameters:**
* content: (Required) An array of content elements that need to be changed to HTML.
* elemId: (Required) The position of the content object in the content array.

### getElementId (elemId)
* Type: Private.
* Short description: A function that creates a usuable ID to identify and element for the language system. 
* Special: This function is used so that if the ID generation is changed it changes everywhere in the same way and no ID mismatches can occur. Returns the generated ID.

**Parameters:**
* elemId: (Required) The counter witch the content object is positioned within the content array.

### displayContent (langFile)
* Type: Public.
* Short description: A function to display content on the page in already present HTML elements. This function should not be confused with the renderAndDisplayContent Function. 
* Special: This function is for example used when the language is changed. The elements are already rendered earlier and now only the content is changed.

**Parameters:**
* langFile: (Required) The langFile that needs to be displayed.

### displayElement (elem, id)
* Type: Private.
* Short description: This function is used to display the contentArray in already existing HTML. It checks for nested elements and gets and displays the content from deeper levels too.
* Special: none.

**Parameters:**
* elem: (Required) The content object from the content array that needs to be displayed. 
* id: (Required) The position of the content object in the content array.

### changeLanguage (lang)
* Type: Public.
* Short description: This function changes the language on the website and calls functions that change the language displayed in the content.
* Special: Also sets the URL with the new language.

**Parameters:**
* lang: (Required) The language the website is changed to in plain text.

### getFieldLanguage (field)
* Type: Public.
* Short description: Every object in the JSON has its values displayed in multiple languages. This function gets the value that corresponds with the language currently displayed on the website from that object.
* Special: Throws an error when the current language is not supported by the website or when an empty object if provided. Returns the value string when the corresponding language is found.

**Parameters:**
* field: An object where the language value needs to be returned from.

### setCommonLanguageFile (langFile)
* Type: Public.
* Short description: A function to set the commonLanguageFile variable that holds the common language file available for further use.
* Special: none.

**Parameters:**
* langFile: (Required) The common language file loaded from the server.

### setErrorMessagesLanguageFile (langFile)
* Type: Public.
* Short description: A function to set the errorMessagesLanguageFile variable that holds the error messages language file available for further use.
* Special: none.

**Parameters:**
* langFile: (Required) The error messages language file loaded from the server.

### setAdditionalLanguageFile (langFile)
* Type: Public.
* Short description: A function to set the additionalLanguageFile variable that holds the additional language file available for further use.
* Special: none.

**Parameters:**
* langFile: (Required) The additional language file loaded from the server.

### getAdditionalLanguageFile ()
* Type: Public.
* Short description: A function to get the additional language file from its variable.
* Special: Returns the additional language file.

**Parameters:**
* This function has no parameters.

### setURL (page, lang, additional)
* Type: Private.
* Short description: Renews the URL with the newly provided parameters.
* Special: Adds an entry to the browser history.

**Parameters:**
* page: (Required) The name of the page that needs to be displayed in the URL.
* lang: (Required) The language that needs to be displayed in the URL.
* additional (Optional) The additional parameter value that needs to be displayed in the URL. If empty the additional parameter won't be displayed in the URL at all.

### getURLLanguage ()
* Type: Public.
* Short description: Gets the language from the URL and returns it.
* Special: Returns the language from the URL in text.

**Parameters:**
* This function has no parameters.

### getURLPage ()
* Type: Public.
* Short description: Gets the page from the URL and returns it.
* Special: Returns the page from the URL in text.

**Parameters:**
* This function has no parameters.

### getURLAdditional ()
* Type: Public.
* Short description: Gets the value from the additional parameter from the URL and returns it.
* Special: Returns the additional parameter from the URL in text. If the additional parameter is not present, the function returns null.

**Parameters:**
* This function has no parameters.

### updateFooterYear ()
* Type: Private.
* Short description: This function updates the year displayed in the footer so it will always display the current year.
* Special: none.

**Parameters:**
* This function has no parameters.

### log (text)
* Type: Public.
* Short description: This function logs any given text to the console.
* Special: The main reason this function is created is to make it clear if a log to the console is there for debugging or permanent. When the code says common.log, it's clear that is should be there and when the code says console.log, it is a temporary log used for debugging that should be removed. Also, there is the benefit that if I ever decide that I should do something with the error logs this now can be done in one convenient place.

**Parameters:**
* text: (Required) The text that must be logged in the console.

### displayErrorMessage (file, fieldName)
* Type: Public.
* Short description: This function displays an error message to a user of the website.
* Special: This should only be used when there is no other option. For example when something cannot be found but the page is found so a 404 message would technically not be correct.

**Parameters:**
* file: (Required) The errorMessages file that contains all default error messages.
* fieldName: (Required) The fieldName that corresponds to a default error in the error messages file.

## ProjectsList file

This JSON file is not coupled to a page but contains the project data that is used on the projects and project-detail pages.


## JSON Fields documentation:

* headers: an array of data where the HTML element is already present in the document. Specifically the headers from a project specification list. The array contains the following headers:
* - overview: Title from the project specification list.
* - year: Element from the project specification list, contains the translations for the list entry: year.
* - version: Element from the project specification list, contains the translations fro the list entry: version.
* - category: Element from the project specification list, contains the translations for the list entry: category.
* - programmingLanguages: Element from the project specification list, contains the translations for the list entry: Programming Languages.
* - tools: Element from the project specification list, contains the translations for the list entry: Used Tools.
* - usedMaterials: Element from the project specification list, contains the translations for the list entry: Used Materials.
* - motive: Element from the project specification list, contains the translations for the list entry: motive, aka why the project was made.
* - versionControl: Element from the project specification list, contains the translations for the list entry: Version Control.
* - processFramework: Element from the project specification list, contains the translations for the list entry: Process Framework.
* - buildBy: Element from the project specification list, contains the translations for the list entry: Build By.

* projects: an array of objects where every object is a project. The fields for the projects array and the project object contain the following data:
* - projectId: The ID from the project generated with the project ID generator.
* - title: The title of the project in multiple languages.
* - year: The year that the project was made, should only contain the four digit number for the year.
* - version: The version of the project. For Example: 1.0.
* - category: The category the project belongs in, in multiple languages. Categories can be: website, app, iot, repair, diy-project, other.
* - programmingLanguages: The programming languages used to build the project with. Just the names, therefore not in multiple languages.
* - usedTools: The tools used to build the project with. Just the names, therefore not in multiple languages.
* - motive: The reason why the project was built, in one short sentence, in multiple languages.
* - versionControl: The versioncontrol used while building the project, in multiple languages. May contain a link but the link will not be clickable.
* - processFramework: The process framework used to develop the project. In multiple languages.
* - builtBy: A short single sentence that tells who build the project. In multiple languages.
* - content: An array of content objects that are rendered in on the page. For more information about the standard content rendering system, see the default JSON structure page on this wiki.

* pictures: a list of pictures used for display on the projects page so users can see in a short visual way where the project is about.



### Raw JSON example:

```json
{
		"headers": {
		"overview":
		{
			"nl": "Overzicht",
			"en": "Summary"
		},
		"year":
		{
			"nl": "Jaar:",
			"en": "Year:"
		},
		"version":
		{
			"nl": "Versie:",
			"en": "Version:"
		},
		"category":
		{
			"nl": "Categorie:",
			"en": "Category:"
		},
		"programmingLanguages":
		{
			"nl": "Programmeertalen:",
			"en": "Programming languages:"
		},
		"tools":
		{
			"nl": "Gebruikte hulpmiddelen:",
			"en": "Tools used:"
		},
		"usedMaterials":
		{
			"nl": "Gebruikte materialen:",
			"en": "Materials used:"
		},
		"motive":
		{
			"nl": "Beweegreden:",
			"en": "Why the project was made:"
		},
		"versionControl":
		{
			"nl": "Versiebeheer:",
			"en": "Version control:"
		},
		"processFramework":
		{
			"nl": "Ontwikkelmethode:",
			"en": "Process framework:"
		},
		"builtBy":
		{
			"nl": "Dit project is gemaakt door:",
			"en": "This project is build by:"
		}
	},
	"projects": [
		{
			"projectId": "The ID of the project here, generated with the projectID generator.",
			"title": 
			{
				"nl": "Naam van het project in het Nederlands.",
				"en": "Name of the project in English."
			},
			"year": "2019",
			"version": "1.0",
			"category": 
			{
				"nl": "De categorie waar het project in behoort.",
				"en": "The category where the project is categorised in."
			},
			"programmingLanguages": "The languages where the project is build with.",
			"usedTools": "The tools that are used to build the project.",
			"motive": 
			{
				"nl": "De beweegreden waarom dit project gebouwd is in het Nederlands.",
				"en": "Why the project was build in English."
			},
			"versionControl": 
			{
				"nl": "Welke versiebeheer er gebruikt is en eventueel een link er naar toe in het Nederlands.",
				"en": "What version control is used for this project with optionally a link to it in English."
			},
			"processFramework": 
			{
				"nl": "Welke ontwikkelmethode er gebruikt is in het Nederlands.",
				"en": "What process framework was used during development in English."
			},
			"builtBy": 
			{
				"nl": "De mensen die het project gemaakt hebben in het Nederlands.",
				"en": "The people who worked on the project in English."
			},
			"content": [
				{
					"type": "paragraph",
					"class": "",
					"onClick": "",
					"nl": "wat tekst",
					"en": "some text"
				}
			],
			"pictures": [
				"",
				""
			]
		}
	]
}
```
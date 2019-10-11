## JSON Common data file

The common JSON data file contains data that is used on all pages of the website. For example the menu and footer data.

## JSON Fields documentation:
* fields: An array of field objects, the field objects contain content data for HTML elements already present in the HTML file of the home page. For more information about the field array, see the common JSON explanation page.


### Raw JSON example:

```json
{
	"fields": [
		{
			"name": "lang_footer",
			"nl": "Website gemaakt door Arthur van Strien",
			"en": "Website build by Arthur van Strien"
		},
		{
			"name": "lang_menuHome",
			"nl": "Home",
			"en": "Home"
		},
		{
			"name": "lang_menuProjects",
			"nl": "Projecten",
			"en": "Projects"
		},
		{
			"name": "lang_menuPhotography",
			"nl": "Fotografie",
			"en": "Photography"
		},
		{
			"name": "lang_menuGallery",
			"nl": "Afbeeldingen Galerij",
			"en": "Picture Gallery"
		},
		{
			"name": "lang_menuEngineerTech",
			"nl": "Techniek & Informatica",
			"en": "Engineering & Technology"
		},
		{
			"name": "lang_menuAboutme",
			"nl": "Persoonlijk",
			"en": "About me"
		}
	]
}
```
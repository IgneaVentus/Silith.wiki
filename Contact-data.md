To edit your contact data, open your data file with any text editor.

## Structure ##

    "contact": {
    	"name": "Company Co.",
    	"logo": "./src/images/logo.png",
    	"phoneprefix": "48",
    	"phone": "999 999 999",
    	"mail": "email@example.com"
    },

## Data ##
Your contact data is made of several fields:

**name** - Is yours or yours company name

**logo** - Is either address or path to yours or yours company logo. It's optional, if you leave it as `""` the site will instead use the name. The suggested path is `./src/images/logo.png`.

**phoneprefix** - Is the country phone code

**phone** - Is your preferred contact number. It will be clickable on site, allowing to call from your website.

**mail** - Is your preferred email address. Akin to phone number, it will be clickable on your website
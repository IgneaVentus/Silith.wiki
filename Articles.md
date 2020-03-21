# Articles #
To edit articles, head to your data file and open it in any editor

## Structure ##
    "articles": [
       {
          "id": "id_one",
          "navname": "Navbar name 1",
          "img": "Background image 1",
          "header": "Article header 1",
          "content": "Contents below header"
       },
       {
          "id": "id_two",
          "navname": "avbar name 2",
          "img": "Background image 2",
          "header": "Article header 2",
          "content": "Contents below header"
       }
    ],

## List ##
`"articles": [ ]`
Is a list of articles on your site. Everything in square brackets is taken into account.

## Article ##
A single article looks like that:

    {
          "id": "id_one",
          "navname": "Navbar name 1",
          "img": "Background image 1",
          "header": "Article header 1",
          "content": "Contents below header"
    }

In case you have multiple articles, add "," before next one.

Each article has these fields:

**id** - this is what the site is using to find this article. If you don't know what this is, just write "One" "Two" "Three" etc.

**navname** - It's the name that will be displayed in navigation bar. You can write whatever you like here.

**img** - Backgroud image for article. You can either give address (http://somesite.com) or point to your own images. There is actually premade images directory (/src/images) to wchich you can point by typing "./src/images/yourfilename"

**header** - Article header. It's text to be displayed in bold letters at the top of article

**content** - Actual content of the article, this is where you want most of the information go.
To edit carousel images, open your data file with any text editor
## Structure ##
    "carousel": [
    	{
    		"title": "Title 1",
    		"caption": "Caption 1",
    		"image": "Image1"
    	},
    	{
    		"title": "Title 2",
    		"caption": "Caption 2",
    		"image": "Image2"
    	}
    ]
## List ##
`"carousel": [ ... ]` is a list of images avaible for your carousel. Everything in square brackets counts and is expected to be of valid structure.
## Image ##
    {
    	"title": "This is a title",
    	"caption": "This is quite a wonderful and catching caption.",
    	"image": "./src/images/image.png"
    }
Each and every image in your carousel is made of these fields:

**title** - Is the title, or header displayed on bottom of your picture. It doesn't show on mobiles.

**caption** - Is a caption shown below the title on the picture. It doesn't show on mobiles.

**image** - Is an address or path to your image. It can either be a link (http://examplepage.com) or a path. There is premade directory named "Images", for wchich, if you place your image inside, the path is `./src/images/youfilename`.

Remember that if you have many images, you must put "," between them
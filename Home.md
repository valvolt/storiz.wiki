Welcome to the storiz wiki!

# The story of Storiz

When I was young, I was a big fan of 'choose your own story' books. As an adult, I discovered amazing visual novels, my favourite being Steins;Gate.

I've wanted to create interactive stories for a long time, but nothing I've found was really what I was looking for.
ChoiceOfGames is great but does not support videos.
Ren'py and the like are amazing but require a lot of time and dedication.

What I wanted was the following:
- I make videos with my phone
- I drop them to a folder
- I quickly write a few lines of text
- and bam, I have a running game.

That's the concept behind Storiz.
And since nobody developed it for me, I decided to code it myself.

On top of that, I wanted to develop an engine which could be used in a 'competitive' environment. In essence, add 'flags' to be collected by reaching certain ends and prevent cheating such as trying one path, seeing it's not going into the right direction, backtrack and use another one.

This goal is now achieved. I am thinking at making cheating even harder as most of my players are actual hackers, but as a story engine it's already very usable.

# How-to guide

Storiz comes with a `tutorial` story containing the equivalent of this how-to guide and demonstrating its features.

## Basics

### Tile

Each of the story pages is called a Tile. A story is made of several tiles, linked to each other. When you click on a button, you are sent to the next tile.
All tiles are declared in a single file. In its basic form, it looks like this.

    "Tiles": [
      {
        "id": "1",
        "title": "my first tile",
        "text": "my tile text",
        "picture": "my_folder/picture.jpg",
        "choices": [
          {
            "text": "first choice",
            "to_tile": "2"
          },
          {
            "text": "second choice",
            "to_tile": "3"
          }
        ]
      }
    ]

### Title

The title is a simple string, which will be displayed at the top of the tile. A title is optional.

### text

The text part is what you are reading right now. It is optional, for example for stories based only on pictures and videos. The text part supports HTML tags such as &lt;b&gt; to make the text <b>bold</b>, for example. For more info on HTML tags, have a look <a target="new" href="https://www.w3schools.com/TAGs/">here</a>.

### picture

A picture is also optional. To add one to the tile, you have to do the following:
- On your computer, go to the folder where you have downloaded the Storiz engine, then enter the /public sub-folder.
- It is recommended to create a sub-folder for your story if one does not exist already, for example my_folder.
- Store in this subfolder the picture you want for your tile. You may want to rename your picture if its name contains spaces or special characters.
- If your picture is named my_picture.png and is stored in /public/my_story, then the "picture" element of your tile should contain "my_folder/my_picture.png"

The picture will be resized to a height of 300 pixels.
You can find free to use pictures on <a target="new" href="https://pixabay.com">Pixabay.com</a>.

### choices

The choices are the heart of Storiz. It is where the story branches to alternative paths. The 'choices' element is optional, but if not provided, there will be no button to click.

Each choice is composed of a text and a to_tile elements Both elements are required.
- The text element is a string, which will be displayed as a clickable button.
- The to_tile element corresponds to the id of the target tile. If no tile corresponds, you will get an error when you click.

### id

An identifier for the tile. It is required to link tiles together. One tile MUST have the id "1", this is the tile which will be rendered first. Other tiles can have any id, as long as it matches the to_tile of a choice. It can be a number (such as "2" or "56"), but it can be any string (such as "encounter" or "game over").

### The JSON file

All tiles are stored within a single file, in the JSON format. This file must be stored in the /private sub-folder and have a name, such as my_story.json.
You may want to look at other files stored in /private to see how other stories work. It is recommended to have the same name for your filename and for the /public sub-folder where you stored your pictures.

It may happen when you write your tiles to get a syntax error, for example if you miss a curly bracket or a comma. To help you, you can use a JSON Beautifier which will tell you where the error is, such as <a href="https://duckduckgo.com/?q=json+beautifier&ia=answer">this one</a>.

To add your story to the catalogue of available stories on the server, you need to edit the file /private/stories.json and to add an entry for your story there. The filename must be the name of your .json file. The description can be any text you want, the description supports HTML tags.

To test your story, run the server by doing the following:
- open a terminal window
- go to the storiz directory
- type 'meteor' and hit enter


We have now covered the basics. You are already armed for creating some cool interactive stories !


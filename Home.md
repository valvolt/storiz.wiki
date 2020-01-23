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

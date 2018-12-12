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

# How-to...

## .. create a story?

Check the content of /stories/, a few demo stories are waiting for you.
The one which runs by default (loaded by server/main.js) is features.json, which shows you all you can do with Storiz.

The *Name* will be the title of your web page and will appear at the very top of your web browser.

A story is composed of pages called Tiles. Each tile should be added to the *Tiles* array and is built as follows:

    {
      "id": "1",
      "title": "Hello, World",
      "text": "My first tile",
      "video": "hello.webm",
      "picture": "building.jpg",
      "map": [
            {
              "shape": "poly",
              "coords": "244,198,240,97,228,83,209,87,204,100,201,126,204,199",
              "to_tile": "1",
              "item": "oneEuro"
            }
      ]
      "choices": [
        {
          "text": "This option leads to tile 2. It will enable if you find one euro and it will consume it",
          "to_tile": "2",
          "requires": "oneEuro",
          "uses": "oneEuro"
        },
        {
          "text": "This option leads to tile 3",
          "to_tile": "3"
        },
      ]
    }`

The `id` is like the paragraph number in choose-your-own-adventure books. Each tile has its own unique id. If more than one tile has the same id, one will be picked-up at random.
`title` goes on top of the page, `text` goes under the picture and is the main content of your tile. `video` is the video which will automatically run. Record a webm or mp4 video, drop it to the /public folder and make sure the name matches. `picture` is used if you don't specify a video. Basically, if there is a video, it will run. If you don't include the line `"video" : "hello.webm"` line, then the picture will be displayed instead. Of course, if you include a video, you can skip the picture line. Same thing, put your picture in the /public folder and make sure the name matches.
You can create as many `choices` as you want. Each of them sport some text (displayed as a button) and a `to_tile` which corresponds to the id of the tile you want to display when clicking.
You can also make a clickable picture thanks to the `map` option. Just specify the coordinates and shape as you would in a standard image map.
All choices (from `choices` or from `map`) can be used to manage an inventory. What appears under `item` (string or array) will be added to your inventory under the My Stuff section. `requires` will disable the choice (grey out) or map option (simply remove it) if the necessary item(s) are not present in the inventory. `uses` will remove the item(s) from the inventory if this choice is clicked.

## .. define equipment?

All equipment items should be defined in the *Stuff* array and are defined as follows:

    {
      "key": "carKey",
      "name": "The key of your car",
      "description": "The key of your Tesla car. Tied to a 'Super Mario' keychain."
    }

The `key` is the technical name of your item. Use it in choices with the `item`, `requires` and `use` options. `name` will appear on the left of the My Stuff table along with the `description`.

## That's it !

That's all, really. Look at the source code of the files in /stories for inspiration, create as many tiles as desired and enjoy your first story !

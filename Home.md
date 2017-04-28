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

The current version does the job, but I want to turn it into something which could be used in a 'competitive' environment. In essence, add 'flags' to be collected by reaching certain ends, store them in the server for proving you achieved the goal, and prevent cheating such as trying one path, seeing it's not going into the right direction, backtrack and use another one. If I can achieve that, I'll seriously start to work on story content.

Long way to go !

# How-to...

## .. create a story?

Check the content of /server/main.js, three demo stories are waiting for you (SAMPLE, SIMPLE PATH and HEAT MAP).
Comment-out the SAMPLE content and write the following:

A story is composed of pages called Tiles. Each tile is built as follows:

`Tiles.insert({
  "id": "1",
  "title": "Hello, World",
  "text": "My first tile",
  "video": "hello.webm",
  "picture": "building.jpg",
  "choices": [
    {
      "text": "This option leads to tile 2",
      "to_tile": "2"
    },
    {
      "text": "This option leads to tile 3",
      "to_tile": "3"
    },
  ]
}),`

The `id` is like the paragraph number in choose-your-own-adventure books. Each tile has its own unique id.
`title` goes on top of the page, `text` goes under the picture and is the main content of your tile. `video` is the video which will automatically run. Record a webm video, drop it to the /public folder and make sure the name matches. `picture` is used if you don't specify a video. Basically, if there is a video, it will run. If you don't include the line `"video" : "hello.webm"` line, then the picture will be displayed instead. Of course, if you include a video, you can skip the picture line. Same thing, put your picture in the /public folder and make sure the name matches.
You can create as many `choices` as you want. Each of them sport some text (displayed as a button) and a `to_tile` which corresponds to the id of the tile you want to display when clicking.

That's all. Create as many tiles as desired, give them all their unique id and enjoy your first story !

## .. use equipment?

[TODO - have a look at SAMPLE for a demo]

## .. use clickable pictures?

[TODO - have a look HEAT MAP for a demo]

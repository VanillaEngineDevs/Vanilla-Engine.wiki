To add custom songs, all you need to do is make a folder for your weeks in `./music/` with the songs in it

(MUSIC EXAMPLE) 
```lua
if song == 3 then
	inst = love.audio.newSource("songs/week1/dadbattle/inst.ogg", "stream")
	voices = love.audio.newSource("songs/week1/dadbattle/voices.ogg", "stream")
elseif song == 2 then
	inst = love.audio.newSource("songs/week1/fresh/inst.ogg", "stream")
	voices = love.audio.newSource("songs/week1/fresh/voices.ogg", "stream")
else
	inst = love.audio.newSource("songs/week1/bopeebo/inst.ogg", "stream")
	voices = love.audio.newSource("songs/week1/bopeebo/voices.ogg", "stream")
end
```

You may be thinking adding charts to FNFR will be hard, especially since FNFR uses lua and FNF uses json charts

That's not the case at all, custom charts in FNFR are not hard

Make sure you have python installed https://python.org/
Go to the tools folder that came with the source code
Run this command `python funkin-json.py ExampleSong1.json` (Or you can drag and drop)
After that you should have a lua file called `ExampleSong1.lua`
Just drop the chart into a folder like `charts/ExampleWeek/ExampleSong1.lua`
Do the rest with other `songs/difficulties`
NOTE TO HELP SPEED IT UP: You can also drag and drop the files onto the terminal after you input “python funkin-json.py ”

NOTE: IF SONG GETS STUCK ON COUNTDOWN THEN USE `funkin-json-sniff`

FOR PSYCH CHARTS: You HAVE to remove all song events in order for the chart to work

FOR CHARTS WITH SPECIAL NOTES: Make sure to remove them or else they will show up as a normal note in FNFR. They also have a chance to crash the game


After that do this in the initUI function
```lua
if song == 3 then
	weeks:generateNotes(love.filesystem.load("songs/week1/dadbattle/" .. difficulty .. ".lua")())
elseif song == 2 then
	weeks:generateNotes(love.filesystem.load("songs/week1/fresh/" .. difficulty .. ".lua")())
else
	weeks:generateNotes(love.filesystem.load("songs/week1/bopeebo/" .. difficulty .. ".lua")())
end
```
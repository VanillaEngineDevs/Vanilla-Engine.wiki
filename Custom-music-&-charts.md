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

After that do this in the initUI function
```lua
if song == 3 then
	weeks:generateNotes(love.filesystem.load("songs/week1/dadbattle/dadbattle-" .. difficulty .. ".json")())
elseif song == 2 then
	weeks:generateNotes(love.filesystem.load("songs/week1/fresh/fresh-" .. difficulty .. ".json")())
else
	weeks:generateNotes(love.filesystem.load("songs/week1/bopeebo/bopeebo-" .. difficulty .. ".json")())
end
-- Replace the week1/fresh with the path to the song
```
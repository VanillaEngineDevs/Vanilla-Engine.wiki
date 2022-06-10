To add custom songs, all you need to do is make a folder for your weeks in “./music/” with the songs in it

(MUSIC EXAMPLE) 

You may be thinking adding charts to FNFR will be hard, especially since FNFR uses lua and FNF uses json charts

That's not the case at all, custom charts in FNFR are not hard

Make sure you have python installed https://python.org/
Go to the tools folder that came with the source code
Run this command `python funkin-json.py ExampleSong1.json` (Or you can drag and drop)
After that you should have a lua file called `ExampleSong1.lua`
Just drop the chart into a folder like `charts/ExampleWeek/ExampleSong1.lua`
Do the rest with other `songs/difficulties`
NOTE TO HELP SPEED IT UP: You can also drag and drop the files onto the terminal after you input “python funkin-json.py ”

NOTE: IF SONG GETS STUCK ON COUNTDOWN THEN USE funkin-json-sniff

FOR PSYCH CHARTS: You HAVE to remove all song events in order for the chart to work

FOR CHARTS WITH SPECIAL NOTES: Make sure to remove them or else they will show up as a normal note in FNFR. They also have a chance to crash the game


After that do this in the initUI function
![image](https://user-images.githubusercontent.com/96344386/172978332-7fcb302f-5033-4b5d-b8da-bfbfae3846fd.png)

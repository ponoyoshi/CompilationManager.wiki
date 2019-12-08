CompilationManager uses a txt file to load sections in your storyboard.
This file is called compilation.txt (it's created as soon as you add the effect in your project)

Each line of the file is a new section of your compilation, you can add many sections as you want.
Removing the first line is not recommended.

### Parameters description

- startTime = the start time of your section (in ms)
- endTime = the end time of your section (in ms)
- artistName = the name of the current song artist
- songName = the name of the current song
- backgroundID = the ID of your background located in sb/bg folder ([info](https://github.com/ponoyoshi/CompilationManager/wiki/Add-Backgrounds))
- backgroundStyle = the ID of the background style ([info](https://github.com/ponoyoshi/CompilationManager/wiki/Background-Styles-&-IDs))

### Example of txt configuration:
    startTime;endTime;artistName;songName;backgroundID;backgroundStyle
    10742;34208;testArtist1;testSong1;0;4
    38458;63721;testArtist2;testSong2;1;8
    68849;82848;testArtist3;testSong3;2;6
CompilationManager uses a txt file to load sections in your storyboard.
This file is called compilation.txt (it's created as soon as you add the effect in your project)

Each line of the file is a new section of your compilation, you can add many sections as you want.
Removing the first line is not recommended.

### Example of txt configuration:
    startTime;endTime;artistName;songName;backgroundID;backgroundStyle
    10742;34208;testArtist1;testSong1;0;4
    38458;63721;testArtist2;testSong2;1;8
    68849;82848;testArtist3;testSong3;2;6
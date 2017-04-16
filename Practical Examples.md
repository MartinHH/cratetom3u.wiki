Here are some practical examples for different use cases:

# Basic OSX example

To export `.crate`-files to `.m3u`-files that can actually be played via Itunes etc, you need to prepend a `/` to the audio file paths in the `.m3u`-files using the `-a`/`--add` option. So for exporting a whole directory, the syntax is:

`cratetom3u -a / path_to_crate_dir path_to_destination_dir`

Here is how this would look when exporting the subcrates from our example setup to  `~/Desktop/Playlists`:

````
mymachine:~ user$ cratetom3u -a / ~/Music/_Serato_/Subcrates/ ~/Desktop/Playlists/
[cratetom3u]: Wrote 3 tracks to Club%%Bangers.m3u
[cratetom3u]: No tracks found in Club.crate, so no output file was created
[cratetom3u]: Wrote 3 tracks to Radio%%MC_EG_Feature.m3u
[cratetom3u]: No tracks found in Radio.crate, so no output file was created
````

# Exporting to `.m3u8`

Some audio players only support playlists that are encoded in UTF-8 character encoding. Typically, these files use `.m3u8` instead of `.m3u` as extension. To create such files, you can use the `-c`/` --charset` and `-s`/`--suffix` options like this:

`cratetom3u -s .m3u8 -c UTF-8 path_to_crate_dir path_to_destination_dir`

Here is an example:

````
mymachine:~ user$ cratetom3u -s .m3u8 -c UTF-8 ~/Music/_Serato_/Subcrates/ ~/Desktop/Playlists/
[cratetom3u]: Wrote 3 tracks to Club%%Bangers.m3u8
[cratetom3u]: No tracks found in Club.crate, so no output file was created
[cratetom3u]: Wrote 3 tracks to Radio%%MC_EG_Feature.m3u8
[cratetom3u]: No tracks found in Radio.crate, so no output file was created
````

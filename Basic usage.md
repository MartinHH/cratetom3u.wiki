**Please note that CrateToM3U is a command line too - if you're not comfortable working with the command line, it might not be the right tool for you.**

For all examples, we use this very simple crate structure:
![example crates screenshot](https://raw.githubusercontent.com/wiki/MartinHH/CrateToM3U/example_crates.png)

# Directory mode

For exporting a full directory of crates, the usage is:

`cratetom3u path_to_crate_dir path_to_destination_dir`

So if in our example, we want to export all of our subcrates to `~/Desktop/Playlists`, we can do it like this:

```
mymachine:~ user$ cratetom3u ~/Music/_Serato_/Subcrates/ ~/Desktop/Playlists/
[cratetom3u]: Wrote 3 tracks to Club%%Bangers.m3u
[cratetom3u]: No tracks found in Club.crate, so no output file was created
[cratetom3u]: Wrote 3 tracks to Radio%%MC_EG_Feature.m3u
[cratetom3u]: No tracks found in Radio.crate, so no output file was created
```

# File mode

For exporting a single `.crate`-file, we have to add the `-f` or `--filemode` option:

`cratetom3u -f path_to_crate_file path_to_destination_file`

So if we want to export just one of the crates onto the desktop, we can do it like this:

```
mymachine:~ user$ cratetom3u -f ~/Music/_Serato_/Subcrates/Radio%%MC_EG_Feature.crate ~/Desktop/MC_EG_Feature.m3u
[cratetom3u]: Wrote 3 tracks to /Users/user/Desktop/MC_EG_Feature.m3u
```

# Warning

In most cases, the `.m3u`-files created with the above examples will not work. See the [[Practical examples|Practical examples]] page for more practical examples.
This is a fully bloated guide to setting up a music server with mpd, beets and beetwerk from scratch. If you only need the beetwerk part, [skip the rest.](#beetwerk)

# unix
So far, beetwerk has been tested on Arch Linux and Debian. It should work on any POSIX OS, that runs nodejs and python2. You probably have very strong opinions on what is the _right_ system anyway, so choose what you like.

# mpd
While this is not a hard dependency, it makes a lot of sense to choose [mpd](http://www.musicpd.org/) as your music server.

### reasons
* built from the ground up as a server
* everyone in the LAN can access/modify the playlist
* [lots of clients](http://www.musicpd.org/clients/) for terminals, browsers, X11/Wayland and about every smartphone

### config
Set up the typical stuff (`man 5 mpd.conf`), such as the music library path and make sure that you enable [replaygain](https://en.wikipedia.org/wiki/Replaygain) (set it to "track"). When you wish to play full albums, you may set it temporarily to "album" in your client.

### client
If you don't know which client you should use, check out:
* [ncmpcpp](http://ncmpcpp.rybczak.net/) (terminal)
* [cantata](https://code.google.com/p/cantata/) (graphical)
* [ympd](https://github.com/notandy/ympd) (browser, host it on your server)

# beets

# beetwerk

# display
Now that you have your all-new sorted library with shiny tags, it's time to set up some fancy display device. Basically anything will do, but make sure it is huge and easy to read. In our hackerspace, we have a reverse engineered a nice Lumino display for that purpose [(more information, in german).](http://wiki.bytewerk.org/index.php/LED-Laufschrift_fürs_Vereinsheim)

![](http://33.media.tumblr.com/8eaef46b3fa30ccee0fbdc24d600cbb6/tumblr_n2l6gxBgN21tsuixao1_1280.jpg)
# About

![](assets/sample.gif)

Spotitube is a CLI application to programmatically authenticate to your Spotify account, fetch some music collections and synchronize them locally relying on a set of providers, keeping track of playlists files, inserting metadata informations, album artworks, songs lyrics and maximizing audio quality.

The project was born as per two needs. First one was wanting to learn some _GO-lang_ basics. And, on the other hand, I needed to automate the process of synchronize the songs I wanted to download, which was composed by the following phases:

- Keep track of music I want to download
- Find the best song file I can
- Download it
- Apply correct metadata

## Usage

The most common way to use it is to synchronize your library:

```bash
spotitube -folder ~/Music
```

If you want to synchronize a playlist/album:

```bash
spotitube -folder ~/Music -playlist $playlist_uid -album $album_uid
```

Spotitube supports aggregating multiple collections in a single synchronization flow:

```bash
# library synchronization is done by default
# if no other collection is asked
spotitube -folder ~/Music
# to synchronize both a playlist/album and the library
spotitube -folder ~/Music \
    -playlist $playlist_uid \
    -library
# to synchronize a playlist/album and fix some already
# synchronized tracks
spotitube -folder ~/Music \
    -album $album_uid \
    -fix "~/Music/Artist - Song.mp3"
```

As have been noticed, few flags tend to be always unchanged, as the `-folder` or the `-playlist`, and it's either boring to always write them if they stick to the same value, or difficult to remember them. To simplify the management of such scenario, a configuration file can be used at `~/.config/spotitube`:

```yaml
# the value below is used in case no -folder flag
# is passed exlicitely to spotitube
folder: ~/Music
# the values of these aliases are possibly replaced
# with the ones passed as -playlist|album flags values
aliases:
    - my_playlist: spotify:playlist:whateverUid
    - another_playlist: spotify:playlist:anotherUid
```

### Troubleshooting

Few additional flags have been implemented to simplify the troubleshooting and bugfixing process:

1. `-log` will append every output line of the application to a logfile, located inside the `-folder` the music is getting synchronized in.
2. `-debug` will show additional and detailed messages about the flow that brought the code to choose a song, instead of another, for example. Also, this flag will disable parallelism, in order to have a clearer and more ordered output.
3. `-simulate` will make the process flow till the download step, without proceeding on its way. It's useful to check if searching for results and filtering steps are doing their job.
4. `-disable-gui` will make the application output flow as a simple CLI application, dropping all the noise brought by the GUI-like aesthetics.

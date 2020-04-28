# Installation

Spotitube binaries and packages are hosted on GitHub, in project's [_Releases_ section](https://github.com/streambinder/spotitube/releases). It actually supports all the common platforms known, such as generic Linux/Unix systems and Windows.

For Solus-Project, RedHat-based, Debian-based distributions users, there's an installable package, while for the others Linux/Unix systems users a generic binary can be used. For Windows users, an _exe_ binary variant is there, too.

## Dependencies

Dependencies on which the code base is relying to be provenly working follow:

Name         | Type    | Version
:----------- | :------ | :------
`golang`     | compile | 1.14.2
`youtube-dl` | runtime | latest
`ffmpeg`     | runtime | 4.2.2
`xdg-open`   | runtime | 1.1.3

## Updating

Theoretically, Spotitube is taught to be self-updated if not running an updated version. Anyway, nothing forbids you to download and install latest package/binary over the old one.

## Package manager

Installation from repositories is only available for Solus-Project users which have enabled [`ashtray`](/doc/ashtray) repository:

```bash
eopkg it -y spotitube
```

## Building from source

Behind this tool there's a Spotify application that gets called during the authentication phase, which Spotify gives permissions to, to read many informations, such as the user name, library and playlists. When you use _Spotitube_ for the very first time, Spotify will ask you if you really want to grant this informations to it.

The Spotify application gets linked to this go-lang code using the `SPOTIFY_ID` and the `SPOITIFY_KEY` provided by Spotify to the user who created the application (me). It's not a good deal to publicly hardcode these application credentials into the source code (as I previously was doing), letting anyone to see and use the same ones and letting anyone to pretend to be _Spotitube_, being then able to steal such informations, hiding his real identity. This is the reason behind the choice to hide those credentials from the source code, and applying - expliciting as environment variables - them during the compilation phase.

If you want, you can easily create an application to the Spotify [developer area](https://beta.developer.spotify.com/dashboard/applications) and use your own API credentials.

For the ones moving this way, `SPOTIFY_KEY` is associated to `SPOTIFY_ID`: if you create your own app, remember to override both values provided to you by Spotify developers dashboard. In order to do so, keep in mind that during the compilation phase, if `SPOTIFY_KEY` and `SPOTIFY_ID` variables are shell-exported as environment keys, the build instructions will take care of hardcoding them into the binary. If no environment key is found, the resulting binary will need ones everytime its getting executed (still, as environment keys).

By default, the application is coded to use the following redirect URIs:

- `http://127.0.0.1:8080/callback`
- `http://localhost:8080/callback`
- `http://spotitube.local:8080/callback`

Assure you configure your Spotify application to allow them.

### Build instructions

```bash
go get github.com/dreadl0ck/zeus
git clone https://github.com/streambinder/spotitube
cd spotitube
zeus build-linux|build-windows
```

If you want to install it widely in the system:

```bash
zeus install
```

Passing Spotify API credentials:

```bash
# the following SPOTIFY_ID and SPOTIFY_KEY are bogus
SPOTIFY_ID=YJ5U6TSB317572L40EMQQPVEI2HICXFL \
    SPOTIFY_KEY=4SW2W3ICZ3DPY6NWC88UFJDBCZJAQA8J \
    zeus build-linux|build-windows
```

### Build using Go tool

As Spotitube is built in Go, you can use the standard method to build it:

```bash
go get github.com/streambinder/spotitube
```

Anyway, take into account that this method won't hardcode Spotify API credentials: as already mentioned, you will need to make them exported at runtime.

### Running on Windows

- For each of the following assets, either install it (making sure their binary path is exported as part of the `%PATH%` variable) or put it in the same folder: `youtube-dl` ([ytdl-org.github.io/youtube-dl](https://ytdl-org.github.io/youtube-dl/download.html)), `ffmpeg` ([ffmpeg.zeranoe.com](https://ffmpeg.zeranoe.com/builds/)), `spotitube` (pick the `exe` variant release).
- Enter the `cmd`
- If you didn't follow the `%PATH%` method, enter the folder in which all the downloaded assets are located
- Run `spotitube` and enjoy
# Audio

![Last Updated](https://img.shields.io/github/last-commit/HariSekhon/Knowledge-Base?path=audio.md&label=Last%20Updated&color=green)

<!-- INDEX_START -->

- [Spotify](#spotify)
- [Shazam](#shazam)
- [Migrate Playlists Between Music Platforms](#migrate-playlists-between-music-platforms)
- [Shazam Songs while using Headphones on Mac](#shazam-songs-while-using-headphones-on-mac)
  - [Automatically Switch to Using Multi-Output Device when Connecting Headphones](#automatically-switch-to-using-multi-output-device-when-connecting-headphones)
- [MP3 Metadata Editing](#mp3-metadata-editing)
  - [Setting Author and Album metadata](#setting-author-and-album-metadata)
  - [Setting Track Number metadata](#setting-track-number-metadata)
  - [Recursively Set Metadata](#recursively-set-metadata)
    - [Recursively Set Artist and Album](#recursively-set-artist-and-album)
    - [Recursively Set Track Order](#recursively-set-track-order)
- [Metadata Tools](#metadata-tools)
  - [MusicBrainz](#musicbrainz)
    - [MusicBrainz API](#musicbrainz-api)
    - [Picard](#picard)
- [Memes](#memes)
  - [Marketing Matters](#marketing-matters)

<!-- INDEX_END -->

## Spotify

Popular streaming music service.

See the [Spotify](spotify.md) page for more Spotify tips.

[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Spotify-Playlists&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Spotify-Playlists)

## Shazam

Listens to a song and matches its name using an online database.

See the [Shazam](shazam.md) page.

## Migrate Playlists Between Music Platforms

See the [Spotify](spotify.md) page.

## Shazam Songs while using Headphones on Mac

Capture those tunes from your favourite movies or TV shows while you're listening with headphones.

Create an aggregate multi-output audio device with your headphones and a dummy output,
and then point Shazam to the dummy output to link it to the audio.

On Mac, you can do this by:

1. install [Blackhole](https://existential.audio/blackhole/) (choose the 2ch device)

```shell
brew install --cask blackhole-2ch
```

2. restart for the new Blackhole 2ch device to be usable

3. `Cmd`+`Space` to open Spotlight  and search for `Audio Midi Setup App`

or from the command line:

```shell
open -a "Audio Midi Setup"
```

4. Click `+` and `Create Multi-Output Device`
5. Add your headphones and `Blackhole 2ch` to the multi-output audio device
6. Switch the sound output to use the new Multi-Output Device, via GUI or on the command line:

```shell
brew install switchaudio-osx
```

```shell
SwitchAudioSource -t output -s "Multi-Output Device"
```

7. The Shazam app settings follows the system sound input device, set it to use the `Blackhole 2ch` device

```shell
SwitchAudioSource -t input -s "BlackHole 2ch"
```

8. Shazam away!

```shell
open -a Shazam
```

If you want to set the system sound effects, such as moving files,
to go to the multi-output audio device into the headphones too
(to not disturb somebody sleeping next to you) then you may want to go to `System Settings` ->
`Sound` -> `Sound Effects` and set `Play sound effects through` near the top to the Multi-Output audio device.

### Automatically Switch to Using Multi-Output Device when Connecting Headphones

When I connect my AirPods they become the sound input and output device,
and this needs to be switched back to the blackhole input and multi-output device to be able to Shazam again.

You can automate this by triggering the `SwitchAudioSource` command upon a system event using Hammerspoon to trigger
whenever AirPods connect to bluetooth.

Install Hammerspoon as a system event handler to trigger your `SwitchAudioSource` command.

See the Mac page's [Hammerspoon - System Event Handler](mac.md#hammerspoon---system-event-handler) section for
setting up Hammerspoon with the exact Hammerspoon Lua code
I use to trigger this automated switch back to the first Multi-Output and BlackHole input devices found.

[:octocat: HariSekhon/Hammerspoon](https://github.com/HariSekhon/Hammerspoon)

## MP3 Metadata Editing

Use the `id3v2` program to set metadata on mp3 files.

Useful to group a bunch of mp3 files for an audiobook.

### Setting Author and Album metadata

Set the `--author` / `-a` and `--album` / `-A` tags at once so Mac's `Books.app` groups them properly into one audiobook:

```shell
id3v2 -a "MyAuthor" -A "MyAlbum" *.mp3
```

The scripts `mp3_set_artist.sh` and `mp3_set_album.sh` in the [DevOps-Bash-tools](devops-bash-tools.md) repo's `media/`
directory make it slightly easier.

### Setting Track Number metadata

Set the `--track` number for each mp3 file, so they play in the right order:

```shell
i=0
for x in *.mp3; do
  ((i+=1))
  id3v2 -T $i "$x"
done
```

The scripts `mp3_set_track_order.sh` and `mp3_set_track_name.sh` in the [DevOps-Bash-tools](devops-bash-tools.md) repo's `media/`
directory make this slightly easier.

[![DevOps-Bash-tools](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=DevOps-Bash-tools&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/DevOps-Bash-tools)

### Recursively Set Metadata

#### Recursively Set Artist and Album

**XXX: Danger - use only in an audiobook subdirectory, otherwise it'll ruin the metadata of your MP3 library!**

```shell
find . -maxdepth 2 -iname '*.mp3' |
{
  i=0
  while read mp3; do
    ((i+=1))
    id3v2 -a "MyAuthor" -A "MyAlbum" "$mp3"
  done
}
```

#### Recursively Set Track Order

For subdirectories eg. CD1, CD2 etc...

**XXX: Danger - use with care - if misused at the top dir it'd ruin your MP3 library's metadata!**

```shell
find . -maxdepth 2 -iname '*.mp3' |
{
  i=0
  while read mp3; do
    ((i+=1))
    id3v2 -T $i "$mp3"
  done
}
```

## Metadata Tools

### MusicBrainz

Public database of music metadata with a free to use API:

<https://musicbrainz.org/>

#### MusicBrainz API

<https://musicbrainz.org/doc/MusicBrainz_API>

There are MusicBrainz API scripts in [HariSekhon/DevOps-Bash-tools](devops-bash-tools.md):

[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=DevOps-Bash-tools&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/DevOps-Bash-tools)

Unfortunately the API rate limiting is quite bad at 1 request per second per source IP,
and 300 requests per second globally across everybody before they start denying requests with HTTP 503 errors.

This makes the API potentially impractical for large scale programmatic refinement of my extensive
[HariSekhon/Spotify-Playlists](https://github.com/HariSekhon/Spotify-Playlists) repo which has tens of thousands of
tracks that may be queried.

#### Picard

<https://picard.musicbrainz.org/>

[:octocat: metabrainz/picard](https://github.com/metabrainz/picard)

Open source database that can be used to auto-tag music files.

## Memes

### Marketing Matters

![Marketing Matters](images/multimedia_marketing_matters.jpeg)

Euphonica is not a self-contained music player. It is specifically a client for [Music Player Daemon](https://www.musicpd.org/), which acts as the "playback engine" as well as the library manager. In order to use Euphonica, you must have an MPD server up and running first.

This page provides a simple step-by-step guide to a simple setup, enabling you to use Euphonica to play back local music files like a typical music player. More advanced multi-machine setups might have their own guide in the future.

# Prerequisites

- Ensure your system is reasonably up-to-date, especially if you plan on installing Euphonica without Flatpak sandboxing.
- **Use PipeWire instead of PulseAudio for your local audio stack.** This is already the case for most modern distros.
- Check your music library for potential incompatibilities:
    - Tracks from the same release should be placed in their own folder, without tracks from other releases. More specifically, all tracks in the same folder should have the same `album` tag. This ensures file-based album arts work correctly.
    - Using album art files is preferred to having covers embedded in files. These files must be named `cover.png`, `cover.jpg`, or `cover.webp`, as required by MPD itself. 
        - This preference stems from efficiency reasons. Firstly, such an album art will be stored exactly once on disk, saving you some disk space compared to embedding one copy in each track file. Secondly, Euphonica always prefers these files to embedded covers whenever possible, as it would only need to download one file for each _album tag_. Optimisations have also been put in place to reduce duplicated downloads on Euphonica's side, but simply using file-based album arts is still recommended.
    - Tag your tracks as completely as you can. The most important tags are `title`, `album`, `artist`, and `albumartist`. You are encouraged to tag your tracks with information from [MusicBrainz](https://musicbrainz.org/) and provide MusicBrainz IDs under the `musicbrainz_albumid`, `musicbrainz_artistid`, and `musicbrainz_trackid` tags. Euphonica can take advantage of these MusicBrainz IDs to look up metadata with much greater accuracy and hit rate than using natural-language titles and names, which might be subject to varying punctuations and spellings. 

> [!TIP]
> Use [Beets](https://beets.io/?trk=public_post-text) to automate tagging large libraries. Euphonica is tested against Beets-tagged libraries. **If you already have your own tags and wish to keep them, be sure to back them up first.**

# Install & configure MPD
## Installation

MPD is in the official repositories of most popular Linux distributions, so you can install it using your system's package manager.

**Ubuntu / Debian:**
```bash
sudo apt update
sudo apt install mpd
```

**Fedora:**
```
sudo dnf install mpd
```

**Arch Linux:**
```
sudo pacman -S mpd
```

Once installed, the MPD service won't be active by default on most modern systems. You'll set that up later, after the configuration is complete.

Once MPD is installed, you need to configure it to point to your music library and specify how it should handle audio output. The configuration is done in the mpd.conf file.

## Configuration

MPD can't work right away as it has to be adapted to the specifics of your hardware and library. This is done via the `mpd.conf` file.

Detailed instructions are [provided in MPD's own documentation](https://mpd.readthedocs.io/en/stable/user.html#configuration). We provide an abbreviated version adapted to Euphonica below.

Setting MPD up as a system-wide service requires root permissions and provides zero benefit to Euphonica. It is therefore highly recommended to simply set MPD up as a user service. This means you should create an empty text file named `mpd.conf` at `$XDG_CONFIG_HOME/mpd/mpd.conf` (usually corresponding to `~/.config/mpd/mpd.conf`).

> [!TIP]
> `$XDG_CONFIG_HOME` is one of many pre-set environment variables containing paths to "default locations" defined by the [XDG Base Directory specifications](https://wiki.archlinux.org/title/XDG_Base_Directory). It is generally good practice to stick to these folders. The variables might not be set by default on your machine, especially on more barebones Linux distros, so the following examples will not use them and will instead write the paths out explicitly. An exception is `$XDG_RUNTIME_DIR`, which seems to be more reliable than specifying `/run/user/${UID}`.

Use the following commands to create the necessary folders and the configuration file:

```bash
# Create the configuration folder in case you don't have one yet
mkdir -p ~/.config/mpd
# Create an empty configuration file in that folder
touch ~/.config/mpd/mpd.conf
# Should you wish to enable playlists support, create a folder for it
mkdir -p ~/.config/mpd/playlists
# MPD also needs a place to store its database and state files. Here we'll follow the XDG Base Directories spec:
mkdir -p ~/.cache/mpd
```

Open your just-created `mpd.conf` with your favourite text editor and follow the next steps.

### Pointing MPD to your library

First, we must tell MPD where to find your music files. Let's assume your music library is stored in `~/Music`. Add the following:

```
music_directory         "~/Music"
```

Note: This path must be readable by the user running the MPD service. As we'll run MPD under our own user, this shouldn't be a problem.

The music files need not be on the same machine as the one running MPD and Euphonica. One can also point MPD to a library stored elsewhere over a network. Please refer to the [satellite setup guide](https://mpd.readthedocs.io/en/stable/user.html#satellite) for more information.

### Database files

Tell MPD where to store its internal database, state, and log files.

```
db_file             "~/.cache/mpd/database"
log_file            "~/.cache/mpd/log"
state_file          "${XDG_RUNTIME_DIR}/mpd.state"
pid_file            "${XDG_RUNTIME_DIR}/mpd.pid"
```

Note how they are all in the folders we have created earlier.

### Binding to an address

MPD is is a server to which clients like Euphonica connect to, so it will need an address. As we're running everything locally for this guide, let's simply set it to `localhost`:

```
bind_to_address		"localhost"
port		        "6600"
```

Port 6600 is MPD's default and is what most people use. Should that collide with something else on your system, please set it to something else. Note that you'll need to set the connection up manually on Euphonica's side later if the above settings are not used.

### Setting up audio outputs

The `audio_output` section defines where audio will be played. Here we'll simply make MPD play audio directly through your machine.

There are many options for local audio playback (PulseAudio, PipeWire, JACK, directly to ALSA, etc). However, Euphonica's internal visualiser only supports PipeWire (and FIFO, but that's something for later). As such, we'll set up a PipeWire output. 

```
audio_output {
    type            "pipewire"
    name            "PipeWire"   # This will be the displayed name in Euphonica's UI.
}
```

### Fancy audio hardware?

By default, PipeWire only outputs PCM and will convert DSD to PCM on-the-fly. If you have a DAC with DSD support (and DSD content), you can enable DSD playback through PipeWire.

```
# Replace the above with this
audio_output {
    type            "pipewire"
    name            "PipeWire"
    dsd             "yes"
}
```

> [!NOTE]  
> PipeWire only supports native DSD, not DSD-over-PCM (DoP). Users with DoP-only hardware can look into using ALSA instead. Guides for other setups will be made at a later date.

Bit-perfect PCM playback requires [editing PipeWire's own config](https://wiki.libre.moe/linux/pipewire/adaptive-sampling) and again hardware support. 

> [!IMPORTANT]  
> Euphonica's PipeWire visualiser backend tries its best to allow PipeWire to vary output sample rate between tracks, but under certain circumstances (like skipping tracks too quickly), it'll still get stuck in a previous rate, causing resampling. If this happens often on your side, consider disabling the visualiser or using it with [a separate FIFO output](https://mpd.readthedocs.io/en/stable/plugins.html#fifo).

### Enabling optional features (recommended)

While not strictly required, adding these to your config file will enable additional capabilities in Euphonica.

- Sticker database: This enables the storage of arbitrary "stickers" without requiring write access to your library. Euphonica uses this to enable album-level rating stars.
    ```
    sticker_file            "~/.cache/mpd/sticker.db"
    ```
    
- Playlists: This allows MPD to save and manage playlists. Euphonica comes with playlist management features, such as saving your current queue as a playlist, queuing & editing existing ones, etc.

    ```
    playlist_directory      "~/.config/mpd/playlists"
    ```

You can now save your `mpd.conf` file and return to the terminal.

For your convenience, here is the complete `mpd.conf`:

<details>
<summary><h3>Example config</h3></summary>

```bash
# Directories & state
music_directory     "~/Music"
db_file             "~/.cache/mpd/database"
log_file            "~/.cache/mpd/log"
sticker_file        "~/.cache/mpd/sticker.db"
playlist_directory  "~/.config/mpd/playlists"
state_file          "${XDG_RUNTIME_DIR}/mpd.state"
pid_file            "${XDG_RUNTIME_DIR}/mpd.pid"

# Audio outputs
audio_output {
    type            "pipewire"
    name            "PipeWire"   # This will be the displayed name in Euphonica's UI.
    # dsd           "yes"        # Optional. Requires dedicated hardware.
}

# Connection settings
bind_to_address     "localhost"
port                "6600"
```

</details>


> [!CAUTION]
> Some popular MPD config presets might include a `metadata_to_use` line, which limits the set of tags MPD will send to clients. This is NOT recommended as it might prevent Euphonica from fetching all the information its features require. If your configuration has this line, we recommend commenting it out for now.

## Starting MPD

MPD is a daemon, which means it's designed to run silently in the background. It waits for commands from a client (like Euphonica) to manage & play your music.

The best way to run MPD is as a user service with `systemd`. This ensures MPD starts and stops with your user session without requiring any manual action.

```bash
systemctl --user start mpd
```

To ensure MPD starts automatically every time you log in, enable the service.

```bash
systemctl --user enable mpd
```

Now check if MPD is up and running:

```bash
systemctl --user status mpd
```

This will show you the status of the daemon. Look for "Active: active (running)".

# Install & configure Euphonica

The recommended way to install Euphonica is via Flathub.

<a href='https://flathub.org/apps/io.github.htkhiem.Euphonica'>
    <img width='240' alt='Get it on Flathub' src='https://flathub.org/api/badge?locale=en'/>
</a>

Should you prefer other ways of installing Euphonica, please refer to [the corresponding README section](https://github.com/htkhiem/euphonica?tab=readme-ov-file#installation).

## Connecting to MPD

You can now boot up Euphonica, usually via a desktop shortcut on your DE. As long as MPD is up and running with the above default address and port, Euphonica will automatically connect to it. However, in case you have to use another port, or are hosting MPD on another machine, the following might appear:

<img width="1043" height="762" alt="image" src="https://github.com/user-attachments/assets/36d817d6-e953-42bc-b4c1-1c6e9adad38e" />

In this case, please follow the button to the Preferences dialogue and enter your address + port manually.

Once the above is done, Euphonica should be ready to use.

## Spectrum visualiser

Euphonica defaults to capturing your PipeWire output for its built-in visualiser. The above configuration involved setting MPD up to output to PipeWire, so the visualiser should work out-of-the-box. However, this might have unintended effects:

- It can turn your microphone on and visualise audio from there too.
- As microphone access is requested, for Bluetooth headphones this will force them into headset mode, crushing audio quality.

The latest versions of Euphonica have added hints to tell PipeWire to "just give it the music" but this might still be unreliable. In that case, it is recommended to explicitly tell Euphonica which device to capture audio from:

<img width="692" height="234" alt="image" src="https://github.com/user-attachments/assets/8ae4d3a4-86c4-4931-9700-4f373fd45e7d" />

Should the above problems persist, you might want to look into using a separate FIFO for the visualiser. This also eases bit-perfect playback as described above. 


> [!IMPORTANT]  
> This approach does **NOT** work on the Flatpak version (for example, when installed via Flathub), as Flatpak sandboxing currently does not facilitate access to anything other than "normal" files, which the FIFO "file" is not.

In your `mpd.conf`, add the following:

```
audio_output {
    type                    "fifo"
    name                    "FIFO"
    path                    "${XDG_RUNTIME_DIR}/mpd.fifo"
    format                  "44100:16:2"
}
```

> [!IMPORTANT]  
> You must restart your MPD server for configuration changes to take effect. To do so, use the following command:
> ```bash
> systemctl --user restart mpd
> ```

Then in Euphonica, open Preferences. In the Connections tab, set the visualiser's data source to FIFO and use the `Browse...` button to point Euphonica to your FIFO file (in most cases, the above configuration would resolve to `/run/user/${UID}/mpd/fifo`, where ${UID} is your Linux user account ID) and ensure that the format string is set to the exact same string specified in `mpd.conf` (in this case, `44100:16:2`).
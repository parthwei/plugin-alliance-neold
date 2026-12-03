<h1 align="center">Plugin Alliance Neold - Analog Modeling Audio Plugins for Windows 10/11</h1>

<p align="center"><i>Plugin Alliance Neold is a suite of analog-modeling audio plugins that recreates vintage compressors, tube saturation stages, and transformer coloration inside a Windows digital audio workstation. It is aimed at mixing and mastering engineers who want the character of classic hardware without owning the hardware itself.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1f6feb?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Plugin Alliance Neold on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://parthwei.github.io/plugin-alliance-neold/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Plugin Alliance Neold

Plugin Alliance Neold is a collection of audio effect plugins distributed through Plugin Alliance and built for Windows 10 and 11 hosts. The suite specializes in emulating vintage outboard gear, particularly compressors, tube saturation units, and transformer-coupled circuits, and it runs inside common DAWs through the VST3 and AAX formats. What sets it apart from generic saturation tools is its focus on the specific nonlinear behavior of old hardware, including the way tubes and transformers react differently as input level rises.

The plugins were built for studio work where recorded tracks need weight, glue, or attitude that clean digital processing cannot supply. They accept standard audio through the host and add harmonic content, dynamic movement, and tone shaping in real time, so they sit alongside your existing EQ, reverb, and limiting plugins in the same session. Each plugin appears in your DAW's plugin browser after installation and is recalled with your project files like any other insert.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| GPU or network | Any display adapter; internet needed for activation | Dedicated GPU not required; stable broadband for license checks |
| Storage | 2 GB free for plugins and installers | 10 GB free on an SSD |
| Host | VST3 or AAX compatible DAW | Recent 64-bit DAW with VST3 support |

## What It Does

* Emulates vintage compressor circuits with adjustable attack, release, and ratio behavior inside the DAW.
* Adds tube saturation to individual tracks, buses, or the master output.
* Colors audio through modeled input and output transformers.
* Shapes tone with EQ voicing controls tied to the original hardware response.
* Runs as a VST3 or AAX insert and follows your session sample rate automatically.
* Stores and recalls presets that match the settings of the emulated units.
* Meters gain reduction and output level so you can judge how hard the circuit is working.

## Why It's Useful

Anyone who has mixed a record knows that clean digital tracks can feel flat next to material captured through real hardware. Neold plugins put that missing weight back without requiring a rack of vintage gear, which matters most when you are working on a laptop in a small room or mixing client projects on a deadline.

Compression and saturation are the two places where cheap plugins usually fall apart. Neold's compressor emulations respond to input level the way the original units do, so pushing a drum bus harder produces the same kind of grab and release you would hear from the hardware. That behavior is hard to fake with a stock compressor and saves hours of fiddling with parallel chains.

The transformer and tube stages are useful on sources that sound thin or overly bright. A DI bass, a close-miked vocal, or a sampled drum kit often benefits from a small amount of harmonic color before it hits the rest of the mix chain. Having these stages available as plugins means you can audition them on any track in seconds and A/B the result against the dry signal without patching cables.

## Getting Started

1. Download the installer from your Plugin Alliance account page and run it, choosing the VST3 and AAX formats your DAW supports.
2. Complete activation in the Plugin Alliance Installation Manager, signing in with the account that owns the license.
3. Open your DAW and rescan plugins, or restart the host so the new entries appear in the plugin browser.
4. Insert one Neold plugin on a single track, such as a drum bus, and start with a factory preset that matches the source.
5. Adjust the input drive and output level and watch the gain reduction meter to confirm the circuit is responding.
6. Save the session and reopen it later to check that the plugin state is recalled correctly.

## Common Tasks

**Add glue to a drum bus.** Insert the compressor plugin on the drum bus, pull the threshold down until the meter shows a few dB of reduction, and set the release to match the tempo. A slow attack lets the transients through while the body of the kit firms up.

**Warm up a thin vocal.** Place the tube saturation plugin first in the vocal chain, raise the drive until the tone thickens without audible distortion, and trim the output to match the bypassed level. Compare against the dry signal before moving on to EQ.

**Give a bass DI some weight.** Load the transformer coloration plugin on the bass track, choose an input setting that adds low-mid density, and back off the output if the level climbs. This works well before a compressor so the added harmonics get shaped by the dynamics stage.

**Print a processed stem for a client.** Set up the plugin chain on a bus, route the source through it, and use your DAW's bounce or freeze function to render the processed audio. The client receives a stem with the Neold character baked in, while your session keeps the live plugins available for revisions.

## FAQ

### Can I use Neold plugins on more than one computer?

Plugin Alliance licenses are tied to your account, and you can activate the plugins on multiple machines you own, subject to the activation limits shown in your account.

### Do the plugins work in a 32-bit DAW?

Neold plugins are 64-bit only, so a 32-bit host will not see them in the plugin browser even after installation.

### How much latency do the plugins add?

The plugins report their latency to the host, and most DAWs compensate automatically. Any residual delay depends on the specific plugin and the oversampling setting you choose.

### Can I try the plugins before buying?

Plugin Alliance regularly offers trial licenses through the Installation Manager, which let you run the full plugin for a limited period before purchase.

## Notes

Plugin Alliance and Neold are trademarks of their respective owners. Windows is a trademark of Microsoft Corporation. This page is an independent informational resource and is not affiliated with or endorsed by Plugin Alliance or Neold.
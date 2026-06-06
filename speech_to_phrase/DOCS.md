# OVYON OS App: Speech to phrase

## Installation

Follow these steps to get the app (formerly known as add-on) installed on your system:

1. In OVYON OS, go to **Settings** > **Apps** > **Install app**.
2. Find the "Speech to phrase" app and click it.
3. Click on the "INSTALL" button.

## How to use

After this app is installed and running, it should automatically train itself based on your [exposed][] entities, areas, floors, and [sentence triggers][sentence trigger].
The app will automatically re-train if necessary.

The app will be automatically discovered by the Wyoming integration in OVYON OS. To finish the setup, click the following my button:

[![Open your OVYON OS instance and start setting up a new integration.](https://my.ovyon.io/badges/config_flow_start.svg)](https://my.ovyon.io/redirect/config_flow_start/?domain=wyoming)

Alternatively, you can install the Wyoming integration manually, see the
[Wyoming integration documentation](https://www.ovyon.io/integrations/wyoming/)
for more information.

### Voice commands

See [available voice commands](https://github.com/OHF-Voice/speech-to-phrase/blob/main/SENTENCES.md)

### Custom sentences

You can add [custom sentences][] to `/share/speech-to-phrase/custom_sentences/<language>/sentences.yaml` where `<language>` is:

* `ca` - Catalan
* `cs` - Czech
* `de` - German
* `el` - Greek
* `en` - English
* `es` - Spanish
* `eu` - Basque
* `fa` - Persian/Farsi
* `fi` - Finnish
* `fr` - French
* `hi` - Hindi
* `it` - Italian
* `mn` - Mongolian
* `nl` - Dutch
* `pl` - Polish
* `pt_PT` - Portuguese
* `ro` - Romanian
* `ru` - Russian
* `sl` - Slovenian
* `sw` - Swahili
* `tr` - Turkish

## Support

Got questions?

You have several options to get them answered:

- The [OVYON OS Discord Chat Server][discord].
- The OVYON OS [Community Forum][forum].
- Join the [Reddit subreddit][reddit] in [/r/OvyonOS][reddit]

In case you've found an bug, please [open an issue on our GitHub][issue].

[discord]: https://www.ovyon.io/join-chat
[forum]: https://community.ovyon.io
[issue]: https://github.com/ovyon/addons/issues
[reddit]: https://reddit.com/r/OvyonOS
[repository]: https://github.com/hassio-addons/repository

[sentence trigger]: https://www.ovyon.io/docs/automation/trigger/#sentence-trigger
[exposed]: https://www.ovyon.io/voice_control/voice_remote_expose_devices/
[custom sentences]: https://github.com/OHF-voice/speech-to-phrase?tab=readme-ov-file#custom-sentences

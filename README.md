# Say for Sovra

Paste text into Sovra and hear it through your speakers. Say uses the local
Voice engine and works without a chat model or a speech-service account.

## Add and use Say

1. In Sovra desktop, open **Plugins → Add from GitHub** and paste
   `https://github.com/Sovra-AI/sovra-say-plugin`.
2. Choose **Add from GitHub**, and wait for Say to appear as **On**.
3. Enter `/say Dinner will be ready at seven.` in chat. You can also open
   **Skills → Read pasted text aloud → Try in chat**, paste your words and send.

You can use the same HTTPS URL or `git@github.com:Sovra-AI/sovra-say-plugin.git`
with `/install-plugin` in chat or **From GitHub** on the Plugins page. You can
also add a local copy by its folder, or load the
[Say catalog](https://raw.githubusercontent.com/Sovra-AI/sovra-say-plugin/main/catalog/catalog.json)
under **From a catalog** and choose **Install**. Say turns on automatically.

Say requires a Sovra desktop build with native Say support. Older builds
can show the plugin as **On** while lacking the `/say` shortcut. Once the
app supports Say, it recognizes an already enabled GitHub installation. On first use,
Sovra installs Voice if needed and reads the pending text when setup finishes.
You can cancel the download or retry it from the reading panel. Setup downloads about 370 MB and needs
1.5 GB of free disk space. An existing Voice installation is reused.

Use **Pause**, **Resume** or **Stop** in the reading panel. Later readings can
start with the first short phrase while the rest is prepared. Startup time
depends on the computer and whether the voice is already loaded.

## Change the voice or speed

Enter `/say-settings` or open **Skills → Change the reading voice and speed →
Open settings**. Choose **Heart**, **Bella** or **Adam**, then pick a speed.
Choices are saved on the computer and apply to the next reading. Voice's
existing read-aloud controls use the same settings.

The plugin's [settings file](skills/say-settings/settings.json) defines the
choices shown by the skill when you add it from GitHub or a folder. The catalog
package uses the same choices built into Sovra. It accepts the supported voice names above and up
to four distinct integer speed percentages between 75 and 150. To change your
own playback preferences, use the settings panel in Sovra.

Sovra plays the audio locally. The Say skills ask for no microphone, shell,
network, or model access. The initial Voice download uses Sovra's built-in
verified installer. For platform support and details on local playback, see
[Sovra's Voice guide](https://github.com/Sovra-AI/SovraHarness/blob/main/docs/voice.md).

## Validate the package

From a SovraHarness checkout, run:

```sh
cargo run --locked -p sovra-skills --example check_repository -- \
  /path/to/sovra-say-plugin Sovra-AI/sovra-say-plugin
```

[MIT License](LICENSE)

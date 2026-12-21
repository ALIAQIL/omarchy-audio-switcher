# Audio Switcher

A small Omarchy bar widget that cycles through the available audio outputs when
you click its speaker icon. It uses Omarchy's `omarchy audio output switch`
command, so it follows the audio devices and mute state managed by Omarchy.

## Install

```sh
omarchy plugin add https://github.com/ALIAQIL/omarchy-audio-switch.git --enable --section right
```

To move it later, use **Setup → Bar** or `omarchy bar move aliaqil.audio-switch`.

## Use

Click the speaker icon in the bar to switch to the next available output. The
widget requires Omarchy and its built-in audio commands; it has no additional
dependencies.

## Remove

```sh
omarchy plugin remove aliaqil.audio-switch
```

## License

MIT. See [LICENSE](LICENSE).

# scoop-bucket

[![Tests](https://github.com/maystudios/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/maystudios/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/maystudios/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/maystudios/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [Transcribber](https://github.com/maystudios/Transcribber), a tray dictation app for Windows 11.

## Install

```pwsh
scoop bucket add maystudios https://github.com/maystudios/scoop-bucket
scoop install maystudios/transcribber
```

Then start Transcribber from the Start menu. Transcribber is an unofficial research project: read the caution box in its [README](https://github.com/maystudios/Transcribber#readme) before you install it.

The Excavator workflow looks for new Transcribber releases every four hours and updates the manifest.

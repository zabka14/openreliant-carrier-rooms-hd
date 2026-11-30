# OpenReliant Carrier Rooms HD

Zabk's HD carrier rooms for [OpenReliant](https://github.com/OpenReliant/openreliant). The movies
are big, so they live here, in Git LFS, and the
[OpenReliant mods collection](https://github.com/OpenReliant/openreliant-mods) takes them in as a
submodule and releases them as `.hog` archives.

| Mod | Folder | What it does |
| --- | --- | --- |
| HD Rooms | [`Rooms/hd-rooms`](Rooms/hd-rooms) | The Reliant's and the Yamato's rooms and crew, upscaled to 1280x960. |

## Installing

Download the mod's `.hog` file and its `.hog.sha256` file from its
[release](https://github.com/OpenReliant/openreliant-mods/releases), put both in the `mods` folder of
your game folder, and turn the mod on in OpenReliant's mods screen.

## Releasing a new version

Raise `Version` in the mod's `mod.ini` and push to `main`. Each day, the collection moves its pin to
this repository's latest commit and releases the mods whose version went up.

# Lara wiki

Lara (Local Agent, Reads & Acts) is an on-device voice assistant for macOS. You hold a key and speak; a local language
model reads the window in front of you and clicks, types or scripts the app to do what you asked. Speech recognition,
the model and screen reading all run on your Mac.

This wiki holds the long-form documentation. The [README](https://github.com/jvermaa/Lara#readme) has the short version.

## Start here

| If you want to | Read |
| --- | --- |
| Build and run Lara from source | [[Installation]] |
| Know why each macOS permission is needed | [[Permissions]] |
| Pick a model tier, or check the downloads | [[Models]] |
| Understand what Lara will and will not do on its own | [[Safety Model]] |
| Change a setting | [[Configuration]] |
| Use the `vector` command line tool | [[CLI]] |
| See how the pieces fit together | [[Architecture]] |
| Fix a problem | [[Troubleshooting]] |
| Get a quick answer | [[FAQ]] |

## A note on names

The product is **Lara**. The code name is **Vector**, and it stays in the places where renaming would cost you
something: the Swift modules (`VectorCore`, `VectorKit`, …), the `vector` command, the `VECTOR_*` settings, the bundle
id `app.vector.Vector` and the `Vector.app` bundle. macOS keys privacy grants to the bundle id, so changing it would
ask every user to grant every permission again.

## Status

Lara 0.1.0 is early software. It has been built and measured on one Mac (M1 Pro, 32 GB, macOS 27.2). Measurements on
other Macs, macOS versions and real voices are the most useful contribution you can make. See
[CONTRIBUTING.md](https://github.com/jvermaa/Lara/blob/main/CONTRIBUTING.md).

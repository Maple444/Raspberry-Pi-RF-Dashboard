# Raspberry Pi RF Dashboard
A program that takes ADS-B aircraft data from ReadSb (a Dump1090 fork that puts this into a JSON file) and turns it into an easy-to-read CLI interface.

It requires an RTL-SDR receiver and anetenna as well as a working Raspberry Pi. During development, a **Raspberry Pi 4** running Debian 13 was used. Performance on older models is not guaranteed.

Takes output data from ReadSb and uses a Python script to make it into a readable format.

In the future, a web dashboard that can be enable on a working Linux server or Docker container will be added.

#### UPDATE (12/3/26)
I've been wanting to return to this project for quite some time, but unfortunately, my Linux server is being moved from overseas to my current home. Because of this, activity has been spare on this project. I intend to return to once I receive my server sometime in early 2027.

> README last updated December 3rd, 2026

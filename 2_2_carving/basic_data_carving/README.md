# Basic Data Carving Test #1

Recover files from the raw FAT32 image inside `11-carve-fat.zip`. The filesystem's
boot sector is damaged, so mounting the image is not the intended recovery method.
The media contains allocated and deleted files in several formats.

Extract the ZIP into a separate working directory and keep the original archive
unchanged. Analyze `11-carve-fat/11-carve-fat.dd`, not the compressed ZIP.

**Credits:** Nick Mikus created this image for the Digital Forensics Tool Testing
project: [original Test 11 — Basic Data Carving Test #1](https://dftt.sourceforge.net/test11/index.html).
The archive includes the original documentation and GNU GPL license; preserve them.

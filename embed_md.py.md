This script is used to embed descriptive metadata from Airtable into WAVE (.wav) files.

# Quick Reference

To embed metadata from Airtable for a single WAVE file, use

`python embed_md.py -dadir /path/to/files -daid example_01.wav`

To embed metadata from Airtbale for a single WAVE file, without validation of the completeness of the metadata, use

`python embed_md.py --no-validation -dadir /path/to/files -daid example_02.wav`
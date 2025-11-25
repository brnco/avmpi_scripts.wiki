This page details how to run `validate_media.py`. This script checks supplied file paths against a MediaConch schema and sends the results to AVMPI's Airtable.

Please note that this script only works with `.dv` and `.mkv` files

# Quick Reference

To validate a single file against a schema, use

`uv run validate_media.py -p /path/to/schema.xml -dadir /path/to/folder -daid digital_asset_id.ext`

To validate every file in a folder, use

`uv run validate_media.py -p /path/to/schema.xml -dadir /path/to/folder`

You don't have to specify a policy, if you leave out the `-p` option, the script will auto-detect which policy to use based on the configuration found in `validate_media_config.json`

# Script operation

Before running the script for the first time, open `validate_media.json` in your favorite text editor and fill in the paths of the XML policy files for the different file extensions. At this time, only 1 policy can be applied to each extension.

You will see printouts in the terminal for the results of each validation attempt. If you're validating more than one file, the script will run the validation on every file before asking about any individual conformance failure.

You will have the option to manually override the fail state of any file -- follow the prompts and review the MediaConch output as it's displayed. Files which initially pass validation are not reviewable.

Once the lists of passing and failing files are finalized, the script will send that info to Airtable, in the Assets base -> QC Log table. Re-running the script will update existing QC Log records if they exist for a particular Digital Asset ID and create new QC Log records if one doesn't currently exist. If more than one QC Log record exists, or more than one Digital Asset record, the script will throw an error.

# Editing the Config File for Policy Auto-Detect

This script takes an argument for a policy to check files against (-p), but it also can auto-detect the file type using a file's extension, and apply a policy for that filetype automatically. At this time, only a single policy per extension is supported.

To set the policy for auto-detect:

1. Open `validate_media_config.json` in your favorite text editor

2. Replace the filepath(s) for the relevant extension(s)

# Notes

At the time of this writing, this script will not work on mixed filesets where multiple file extensions are, themselves, passing. So, if you have a folder of presumably good `.mkv` and `.dv` files, the script will validate them against the supplied schema, `.mkv` say, but then on the next run, against a `.dv` schema, the passing `.mkv`s will fail. Basically, don't run this on folders where there are multiple extensions that are supposed to pass their own schemas; either use a shell script to parse out a particular extension or put them in separate folders.
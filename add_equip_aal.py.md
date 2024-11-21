This page details how to run `add_equi_aal.py.py`. This script allows users to scan a barcode into the terminal and attach the corresponding equipment record to an Asset Action Log.

# Quick Reference

To add an equipment record to an Asset Action Log, run the script as below and follow the prompts

`python3 add_equip_aal.py --auto_id [1234]`

The script will then prompt you to "Please Enter the Barcode Below, or type 'exit' to close"

# Notes

The `auto_id` is a number provided by Airtable, in the Asset Action Log table.

After entering the barcode, the script will attach the corresponding Equipment Record to the Asset Action Log before moving on to the next Barcode.

This script currently only attaches to the `Equipment Used - Asset Action` field.

You'll see error text if the 'auto_id' doesn't exist, or if the barcode couldn't be found in the equipment table.
## Creating a `select_file` for filtering

The `filter_mega353.py` script requires a `select_file`, which is simply a text file containing a list of sample identifiers corresponding to:

1. Unique 4-letter 1KP sample codes
2. Genus and species names
3. Family names
4. Order names
5. Broader group/clade names 

Any combination of these identifiers can be used. An example select file, `select_file_example.txt`, might contain:

```
[Target_name]
QUTB
YHFG
WFBF
HAEU

[Group]
Basalmost angiosperms

[Order]
Chloranthales

[Family]

[Species] 
Blutaparon vermiculare
```

**NOTE**: not all 'levels' in the select file need to be specified. A non-redundant list of 'Target_name' four-letter codes
will be used to select sequences for the filtered bait file. Also note that it doesn't matter if your sample identifiers do not occur under the correct headings (in square brackets) - these headings are provided for clarity only and are ignored by the script. 

This select file should be provided to the script using the command:

`python filter_mega353.py mega353.fasta select_file_example.txt`

---

The GitHub repository provides the comma-separated values file `filtering_options.csv`, which is best viewed in your preferred spreadsheet program. It contains all sample identifiers that can be used in the `select_file`, e.g.:


|Target_name|Group|Order|Family|Species|
|-----------|-----|-----|------|-------|
|QUTB|Basal Eudicots|Berberidopsidales|Aextoxicaceae|Aextoxicon punctatum|
|HAEU|Basal Eudicots|Berberidopsidales|Berberidopsidaceae|Berberidopsis beckleri|
|IWMW|Basal Eudicots|Buxales|Buxaceae|Buxus sempervirens|
|EHNF|Basal Eudicots|Dilleniales|Dilleniaceae|Dillenia indica|

...etc.



**NOTE**: you can reproduce the `filtering_options.csv` file using the command:

`python filter_mega353.py -list_filtering_options`

***
## Full options for `filter_mega353.py`

```
python filter_mega353.py [-h] [-filtered_target_file FILTERED_TARGET_FILE]
                         [-report_filename REPORT_FILENAME]
                         [-list_filtering_options]
                         target_file select_file

positional arguments:
  target_file           The mega353.fasta target file
  select_file           A text file containing taxa to be selected (can be
                        specified at the levels: <Target_name>, <Group>,
                        <Order>, <Family>, <Species>. A non-redundant set of
                        four-letter codes will be used to select sequences

optional arguments:
  -h, --help            show this help message and exit
  -filtered_target_file FILTERED_TARGET_FILE
                        File name for the filtered target set. Default is
                        "filtered_target_file.fasta"
  -report_filename REPORT_FILENAME
                        Filename for the report file. Default is
                        "samples_in_filtered_target_file.csv"
  -list_filtering_options
                        Writes a file named 'filtering_options.csv',
                        containing a list of codes and names that can be used
                        in the 'select.txt' file for filtering

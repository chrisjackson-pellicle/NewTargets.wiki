The `BYO_transcriptomes.py` script can be used to add sequences to the protein-coding gene references in a bait-capture target file, using a chosen set of transcriptomes.

## Important considerations

1. In your target file, gene sequences should be grouped and differentiated by a suffix in the fasta header, consisting of an dash followed by an ID unique to each gene, e.g.:

        >AJFN-4471
        AATGTTATACAGGATGAAGAGAAACTGAAT...
        >Ambtr-4471
        AGTGTTATTCAAGATGAAGATGTATTGTCG...
        >Ambtr-4527
        GAGGAGCGGGTGATTGCCTTGGTCGTTGGT...
    	>Arath-4691
        GAGCTTGGATCTATCGCTTGCGCAGCTCTC...
        >BHYC-4691
        GAAGTGAACTGTGTTGCTTGTGGGTTTCTT...
    	etc.

2. Your transcriptomes should be named with a unique identifier; this can optionally be followed by a dash and additional text, e.g.:

        AVJK.fa
        PPPZ.fa
        etc.

        or

        AVJK-SOAPdenovo-Trans-assembly.fa
        PPPZ-SOAPdenovo-Trans-assembly.fa
        etc.	

3. In the summary report, the sum of new sequences added might differ slightly from the difference between the total number of sequences in the original vs new target files, if the transcriptomes searched already have sequences present in the target file provided.

4. If you are providing your own target taxon names for use in transcriptome hit trimming and frameshift correction (using the -trim_to_refs <taxon_name> flag), you need to provide each taxon name separately e.g.

    `-trim_to_refs species1_name -trim_to_refs species2_name`


---

## Full options for `BYO_transcriptomes.y`
```
python BYO_transcriptome.py [-h] [-num_hits_to_recover <integer>]
                            [-python_threads <integer>]
                            [-external_program_threads <integer>]
                            [-length_percentage <float>]
                            [-hmmsearch_evalue <number in scientific notation; default is 1e-50>]
                            [-trim_to_refs <taxon_name>] [-no_n]
                            [-skip_exonerate_frameshift_fix]
                            target_file transcriptomes_folder


positional arguments:
  target_file           target fasta file containing nucleotide sequences
                        named following the convention e.g. >AJFN-4471
  transcriptomes_folder
                        Folder containing transcriptome files. These can
                        optionally be zipped in .gz or .bz2 format

optional arguments:
  -h, --help            show this help message and exit
  -num_hits_to_recover <integer>
                        Number of HMM hits to recover from each transcriptome,
                        default is 1
  -python_threads <integer>
                        number of threads for multiprocessing pools, default
                        is 1
  -external_program_threads <integer>
                        number of threads for HMMer, mafft, default is 1
  -length_percentage <float>
                        length percentage cut-off for grafting or discarding,
                        default is 0.85
  -hmmsearch_evalue <number in scientific notation; default is 1e-50>
                        Evalue threshold for searching transcriptomes with
                        HMMprofiles, default is 1e-50
  -trim_to_refs <taxon_name>
                        Name corresponding to a taxon present in target file,
                        used for trimming and correcting frameshifts in
                        transcriptome hits
  -no_n                 Remove n characters from transcriptomes hits
  -skip_exonerate_frameshift_fix
                        Do not use Exonerate to fix frameshifts; discard such
                        sequences instead


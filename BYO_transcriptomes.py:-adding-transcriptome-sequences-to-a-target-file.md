## Full options `BYO_tranascriptomes.y`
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


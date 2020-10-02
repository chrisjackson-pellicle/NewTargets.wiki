The `BYO_transcriptomes.py` script can be used to add sequences to the protein-coding gene references in a bait-capture target file, using a chosen set of transcriptomes.

## Step-by-step

1. 







1) After trimming and grafting, all sequences are checked for stop codons by translating them in the first reading frame. If any are found, the second and third reading frames are checked. If an open reading frame is successfully found, the 5' end of the sequence is altered so that it starts in the correct reading frame. A single stop codon can occur in the final 10 codons of any given sequence, to allow for cases where some existing target genes end with a stop codon.

2) If no open reading frame can be found, a second correction step is performed using Exonerate, similar to the process used by HybPiper. For each gene, the sequence corresponding to the longest of the taxon sequences provided for alignment trimming (defaulting to *Arabidopsis*, *Oryza* and *Amborella*) is translated, and used as a protein query against the nucleotide sequence with frameshifts using the protein2genome model. This model is aware of both introns and frameshifts. If more than one hit region is found, hits are ordered, redundant hit ranges (which can occur if your protein has repeats) are removed, and any overlaps are trimmed. If a single hit is found, frameshifts and introns are removed. In both cases, a frameshift- and intron-free sequence is produced. This sequence is then checked for stop codons. If one is found (which can happen when in-frame stop codons are present in the transcript, perhaps due to sequencing/assembly errors, or perhaps these codons are subject to RNA-editing etc) the sequence is removed from the final target file and written to folder '13_gene_sequences_with_uncorrected_frameshifts'. 

**Note**: If your transcript hit diverges from the protein reference in some regions of the protein, Exonerate might not find a match for that region. In such cases, the region(s) between transcript Exonerate hits are padded with Ns, corresponding to the number of codons present in the reference query at these positions (x3).  

**Note**: describe trimming and grafting process, which mean that newly added sequences should NOT be used for phylogenetic analyses themselves.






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


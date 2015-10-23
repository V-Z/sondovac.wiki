Together with the script, we provide the ZIP archive (1.8 GB) that contains exemplary input files for running the script: _Oxalis_ genome skim data as well as the _Ricinus_ cpDNA and mtDNA reference sequences. For generation of the genome skim data see Schmickl et al. (2015) - currently under review.

**The package contains**
* input1_JHCN_Oxalis_corniculata_transcriptome_data-unique_transcripts.fa - reduced data of file JHCN_Oxalis_corniculata_transcriptome_data.fa (only unique transcripts) kindly provided by Prof. Soltis (parameter `-f`). See below for information how to get full dataset.
* input2_Ricinus_communis_reference_plastid_genome.fsa - cpDNA reference (parameter `-c`), GenBank reference number [NC_016736](http://www.ncbi.nlm.nih.gov/nuccore/372450118/)
* input3_J12_Oxalis_obtusa_J12_genome_skim_data_R1.fastq - paired-end genome skim data, file 1 (parameter `-t`)
* input4_J12_Oxalis_obtusa_J12_genome_skim_data_R2.fastq - paired-end genome skim data, file 2 (parameter `-q`)
* input5_Ricinus_communis_reference_mitochondrial_genome.fasta - mtDNA reference (parameter `-m`), GenBank reference number [NC_015141](http://www.ncbi.nlm.nih.gov/nuccore/323649872/)

**The transcriptome input file is unpublished data from G. K.-S. Wong et al.** (hopefully it will be published soon). When the data became public, we will post them here. Data can be now found under

Data can be found under
* http://www.onekp.com/
* http://www.onekp.com/samples/list.php
* http://www.onekp.com/samples/single.php?id=JHCN

The transcriptome FASTA file used for the probe design is named JHCN-SOAPdenovo-Trans-assembly.dnas.out and can be found under JHCN/Assembly/JHCN-SOAPdenovo-Trans-translated/.

Information about how to get access to data download is given in [Matasci N, Hung L-H, Yan Z, Carpenter EJ, Wickett NJ, Mirarab S, Nguyen N, Warnow T, Ayyampalayam S, Barker M, Burleigh JG, Gitzendanner MA, Wafula E, Der JP, dePamphilis CW, Roure B, Philippe H, Ruhfel BR, Miles NW, Graham SW, Mathews S, Surek B, Melkonian M, Soltis DE, Soltis PS, Rothfels C, Pokorny L, Shaw JA, DeGironimo L, Stevenson DW, Villarreal JC, Chen T, Kutchan TM, Rolf M, Baucom RS, Deyholos MK, Samudrala R, Tian Z, Wu X, Sun X, Zhang Y, Wang J, Leebens-Mack J and Wong G K-S (2014) Data access for the 1,000 Plants (1KP) project. GigaScience 3:17](http://www.gigasciencejournal.com/content/3/1/17/).

See [README](https://github.com/V-Z/sondovac/blob/master/README) for explanation of command line parameters.

Download from https://github.com/V-Z/sondovac/releases/tag/sample-data
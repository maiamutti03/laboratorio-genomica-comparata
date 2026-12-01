# Laboratorio genomica comparata
questa è la repository del corso :)

# Kmer based survey

 ` ` ` bash
 # Comando per il quality control delle raw reads appena sequenziate 1
 fastqc/home/PERSONALE/mirko.martini3/Lab_CompGeno/00_practice/00_data/00_reads/SRR11672503_1.fastq.gz 
  
` ` ` bash
# Comando per fare il quality control delle raw reads sequenziate 2
fastqc/home/PERSONALE/mirko.martini3/Lab_CompGeno/00_practice/00_data/00_reads/SRR11672503_2.fastq.gz

` ` ` bash 
# Trimming delle sequenze (prima controllate con quality control)
trimmomatic PE -threads 20 -phred33 SRR11672503_1.fastq.gz SRR11672503_2.fastq.gz SRR11672503_1_paired.fastq SRR11672503_1_unpaired.fastq SRR11672503_2_paired.fastq SRR11672503_2_unpaired.fastq ILLUMINACLIP:/opt/miniforge3/envs/assembly/share/trimmomatic-0.40-0/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36 2> stats_trimmomatic.log

` ` ` bash

conda activate kat
# Comando per analizzare le kmers
kat hist -t <THREADS> -m <MER LENGTH> -o <OUTPUT PREFIX> <paired_1> <paired_2>
kat hist -t 8 -m 27 -o anoste_27 SRR11672503_1_paired.fastq SRR11672503_2_paired.fastq

# Assembly

tmux a -t genome assembly
mkdir 03_GenomeAssembly
cd 03_GenomeAssembly

` ` ` bash
# Comando per il layout

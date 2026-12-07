# Lab Notebook Wiki — Emily Walker

Name: - Emily Walker 

Server: - sphinx.ag.utk.edu

Repository URL: - 

## Setup

Create directory structure and copy necessary files.

```bash
# in my class directory (/lustre/isaac24/proj/UTK0505/ewalke50), make directories for Test 4 and analysis
mkdir Test_4
cd Test_4
mkdir analysis

# copy fasta files for regions of interest (sex-determining)
cd analysis
cp /lustre/isaac24/proj/UTK0505/test4_pangenome_data/CarolinaAsh_hap1_Chr15_8900000-9900000.fasta .
cp /lustre/isaac24/proj/UTK0505/test4_pangenome_data/GreenAsh_hap1_Chr17_25432000-26405000.fasta .
cp /lustre/isaac24/proj/UTK0505/test4_pangenome_data/OregonAsh_hap1_Chr08_12591000-14271000.fasta .
cp /lustre/isaac24/proj/UTK0505/test4_pangenome_data/WhiteAsh_hap1_Chr17_26335000-27288000.fasta .

# activate conda environment (svs) from class
conda activate svs
```

## Step 1: Download PGGB Container

### Commands

Using Apptainer to download PGGB from quay.io

```
conda activate apptainer
apptainer pull docker://quay.io/biocontainers/pggb:0.7.4--h9ee0642_0
```

## Step 2: Create input fasta

### Commands

Compiling fastas into a single file and indexing with samtools

```
nano combine_fastas.sh

# activate snps conda to load samtools (avoid issue with module load)
conda activate snps

bash combine_fastas.sh
```
combine_fastas.sh script:

```bash
# compile fastas and index
cat *fasta > pggb_input.fasta
samtools faidx pggb_input.fasta
```

## Step 3: Run PGGB

### Commands

Create loop script for running PGGB with defined parameters and run

```
nano pggb.sh

# activate apptainer conda environment
conda activate apptainer

bash pggb.sh
```
pggb.sh script (produces 8 output folders from all combinations of parameters in the loop):

```bash
# Conda env: apptainer
eval "$(conda shell.bash hook)"
conda activate apptainer

# This is necessary to avoid conflict between `which` commands.
unset -f which

## The follow three variable assignments show you how you create lists in bash.

# Percent Mapping Identity:
P=(90 75)

# K-mer size
K=(51)

# Segment Length
S=(1000 500)

# Block Length - default 5*S
B=(10000 5000)

for p in ${P[@]}; do
        for k in ${K[@]}; do
                for s in ${S[@]}; do
                        for b in ${B[@]}; do
                                echo "Running with paramters: -p $p, -s $s, -k $k, -$
                                apptainer exec -e -B $PWD /lustre/isaac24/proj/UTK05$
                                pggb \
                                        -i pggb_input.fasta \
                                        -o PGGB_OUT_p${p}_s${s}_k${k}_b${b} \
                                        -n 4 \
                                        -t 10 \
                                        -p $p \
                                        -s $s \
                                        -k $k \
                                        -l $b \
                                        -S \
                                        -m
```

## Step 4: Visualizations 
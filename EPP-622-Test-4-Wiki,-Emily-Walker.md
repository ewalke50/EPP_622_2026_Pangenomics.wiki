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

## 2D visualizations with each set of parameters: 

p75_s1000_k51_b10000
<img width="1550" height="802" alt="image" src="https://github.com/user-attachments/assets/2bc16e87-7e96-44ec-ad41-ec309b1187b4" />

p75_s1000_k51_b5000
<img width="1550" height="828" alt="image" src="https://github.com/user-attachments/assets/c280ab2c-9152-4863-8262-ef5f1963bf8e" />

p75_s500_k51_b10000
<img width="1554" height="746" alt="image" src="https://github.com/user-attachments/assets/ad5f9a7c-7da9-458f-bee7-d306cddad34a" />

p75_s500_k51_b5000
<img width="1552" height="758" alt="image" src="https://github.com/user-attachments/assets/a4b80137-1757-4b5b-bc12-0963f2b34667" />

p90_s1000_k51_b10000
<img width="1550" height="776" alt="image" src="https://github.com/user-attachments/assets/961921cc-c31c-409c-9cd8-3992f11a0525" />

p90_s1000_k51_b5000
<img width="1552" height="864" alt="image" src="https://github.com/user-attachments/assets/859f27d0-d7fd-4a95-a35a-2583ce384513" />

p90_s500_k51_b10000
<img width="1552" height="922" alt="image" src="https://github.com/user-attachments/assets/f61f94bc-56ad-48ab-bf70-b5b62cd2acac" />

p90_s500_k51_b5000
<img width="1552" height="818" alt="image" src="https://github.com/user-attachments/assets/fe010de8-8e2a-4be3-a25a-436269291c59" />

### Notes:

* Block length (b) had the strongest impact on graph complexity 

  -> Sum path-node distance is drastically reduced by changing b=5000 to b=10000, all else equal (e.g., nucleotide smooth sum path-node distance in
     p75_s500_k51_b5000 = 105.48 vs. p75_s500_k51_b10000 = 10.35)

  -> Mean link length is also greatly reduced after increasing block length (e.g., nucleotide smooth mean link length in p75_s500_k51_b5000 = 1,156.26
     vs. p75_s500_k51_b10000 = 192.53)

  -> Number of nodes and edges also reduced (by 10-30K for each set of runs)

  ->2D and 1D graphs with b=10000 look visually much more simplified than b=5000

* Changing p had little impact on length, nodes, and edges
* Increasing s from 500 to 1000 slightly reduced the length but increased the number of nodes and edges 

## Step 5: Persephone

### Notes

* The entire region looks highly syntenic between White and Green Ash.

* There looks to be a ~7kb inversion between White and Green Ash (near 27.37M in White and 26.64M in Green) - synteny block flips
<img width="1580" height="692" alt="image" src="https://github.com/user-attachments/assets/317af4df-285e-4d66-8a56-09910c69a2e7" />

* There looks to be an insertion 
<img width="1624" height="650" alt="image" src="https://github.com/user-attachments/assets/49c8eee0-7181-48b0-b557-13091a1a60ce" />

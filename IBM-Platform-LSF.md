### Job script file

assoc.sh

```
#!/bin/bash

# QSUB OPTIONS
#$ -cwd
#$ -j y
#$ -S /bin/bash
#$ -l mem_free=4G

# BSUB OPTIONS
#BSUB -n 24
#BSUB -e %J.err
#BSUB -o %J.out

export OMP_NUM_THREADS=24

date

rtm-gwas-assoc --openmp --vcf geno.vcf --covar gsc.evec --pheno pheno.txt --alpha 0.05 --rsq 0.981 --no-gxe

date
```

### Submits the job

    bsub < assoc.sh




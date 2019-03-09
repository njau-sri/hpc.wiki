## Batch Job

### Script file

assoc.sh

```
#!/bin/bash

## QSUB OPTIONS
#$ -cwd
#$ -j y
#$ -S /bin/bash
#$ -l mem_free=4G

## BSUB OPTIONS
#BSUB -n 4
#BSUB -e %J.err
#BSUB -o %J.out

export OMP_NUM_THREADS=4

date

rtm-gwas-assoc --vcf geno.vcf --covar gsc.evec --pheno pheno.txt \
    --openmp --alpha 0.05 --rsq 0.981 --no-gxe

date
```

### Submitting jobs

    bsub < assoc.sh

## Interactive Job

    bsub -Is bash

## Job status

    bjobs

## Cancelling a job

    bkill
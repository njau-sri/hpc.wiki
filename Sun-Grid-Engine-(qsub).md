

# Job Type

There are two types of jobs, **Batch Job** and **Interactive Job**

**Batch Job** is for task taking long run time, and requires a job script for submission

**Interactive Job** is for task taking short run time, and provide a computation terminal for command execution

# Batch Job

There are sample job scripts can be download from https://github.com/njau-sri/hpc/tree/master/qsub

### Script file

assoc.sh

```
#!/bin/bash

#$ -cwd
#$ -j y
#$ -S /bin/bash
#$ -l mem_free=4G

export OMP_NUM_THREADS=4

rtm-gwas-assoc --vcf geno.vcf --covar gsc.evec --pheno pheno.txt \
    --openmp --alpha 0.05 --rsq 0.981 --no-gxe

```

### Submitting jobs

    qsub assoc.sh

After task submission, the system assigns task number, 

### 

qstat command to view task status

qdel plus task number to cancel corresponding calculation task.


# Interactive Job

    qrsh


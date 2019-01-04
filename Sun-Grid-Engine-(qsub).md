There are two types of jobs, **Batch Job** and **Interactive Job**

**Batch Job** is usually for task taking long run time, and requires a job script for submission

**Interactive Job** is usually for task taking short run time, and provide a computation terminal for command execution

## Batch Job

Suitable for computing tasks taking long running time

Firstly prepare a task script, and then submit it using `qsub` command

    qsub hello.sh

Sample job scripts can be download from https://github.com/njau-sri/hpc/tree/master/qsub

The **hello.sh** is a job script file, and the contents are

```
#!/bin/bash
#
#$ -cwd
#$ -j y
#$ -S /bin/bash
#
#$ -l mem_free=4G
#

# your code goes here

date
```

The `date` command will be executed to show the current date and time.

Generally, lines starting with `#!` and `#$` in job script file should not be modified, and lines starting with `#` are for comments.

Note that the newline character of job script file must be a single `LF` character (`\n`, Linux, macOS). `CR+LF` (`\r\n`, Windows OS) and `CR` (`\r`, classic Mac OS) formats are not supported.

You can useThe file can be viewed and converted using VI command at the Linux terminal:

### Submitting jobs

    qsub assoc.sh

After task submission, the system assigns task number, 

### 

qstat command to view task status

qdel plus task number to cancel corresponding calculation task.


## Interactive Job

    qrsh


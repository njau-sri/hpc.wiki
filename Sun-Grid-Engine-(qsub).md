There are two types of jobs, **Batch Job** and **Interactive Job**.

**Batch Job** is usually for task taking long run time, and requires a job script for submission.

**Interactive Job** is usually for task taking short run time, and provide a computation terminal for command execution.

## Batch Job

Suitable for task taking long running time.

Firstly, you need to prepare a task script containing some commands to be executed. Sample scripts can be downloaded from https://github.com/njau-sri/hpc/tree/master/qsub

For example, the `hello.sh` is a job script file, and the contents are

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

Note that the newline character of job script file must be a single `LF` character (`\n`, Linux, macOS). Newline format `CR+LF` (`\r\n`, Windows OS) and `CR` (`\r`, classic Mac OS) are not supported.

You can use the `vi` utility to check the newline format,

    vi example.sh

Then enter the command and press **Enter** to show the format.

    :set ff

It is also very easy to perform format conversion. In vi mode, enter the following two commands in turn and press **Enter**.

    :set ff=unix
    :wq

where `:set ff=unix` converts newline characters to `LF`, and `:wq` saves the file and exits. You can also use `:set ff=dos` to convert newline characters back to `CR+LF`.

In addition, conversion between newline format can be performed on Windows OS by using [Notepad++](https://notepad-plus-plus.org/download/).

Notepad++: `Menu Edit > EOL Conversion > Windows (CR LF) / Unix (LF)`

**Submit a job**

To submit a job, use `qsub <job-script-file>` command. For example,

    qsub hello.sh

After submitting the job, a **job-ID** number will be assigned to the job immediately. A log file will be also created for the job, and is named as `<job-script-filename>.o<job-ID>`, e.g. `hello.o5968`.

**Check job status**

    qstat

**Cancel a job**

To cancel a job, use `qdel <job-ID>`. For example

    qdel 5968

## Interactive Job

Suitable for task taking short run time. In login node, type `qrsh` command directly to request a terminal from compute nodes, and then commands can be executed directly.

    qrsh

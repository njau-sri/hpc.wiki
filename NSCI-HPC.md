# Server Information

* [Cluster Status (Campus Network)](http://172.30.0.82/ganglia/)

* [System Information (Campus Network)](http://172.30.0.82/phpsysinfo/)

### IP address

172.30.0.82

### Administrator

Jianbo He (hjbxyz@gmail.com)

Room: F502

### Hardware

Login node: 2* Intel Xeon E5-2609 4C, 16 GB RAM

Compute node 1: 2* Intel Xeon E5-2670 8C, 128 GB RAM

Compute node 2: 2* Intel Xeon E5-2670 8C, 224 GB RAM

Storage: 24 TB

# Remote Login

### Windows

Download and install the **PuTTY** software

https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

Type the IP address and click **Open** button

![PuTTY Configuration](https://github.com/njau-sri/hpc/blob/master/html/img/putty1.png)

![PuTTY Terminal](https://github.com/njau-sri/hpc/blob/master/html/img/putty2.png)

### Linux, macOS

    ssh username@172.30.0.82

# Job Scheduler

The login node is only used for job submission and file transferring.

It is **!!! FORBIDDEN !!!** to execute job commands directly for computation.

Jobs can only be submitted through **Sun Grid Engine**.

[Sun Grid Engine](Sun-Grid-Engine-(qsub))


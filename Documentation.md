# CLI tessfpe Tools

The following documents how to use the Observatory Simulator with the `tessfpe` python module and its associated command line tools. This software can be found at:

[https://github.com/TESScience/FPE/](https://github.com/TESScience/FPE/)

## Installation

The only things that must be installed on the platform prior to using this software are:

1. A C/C++ compiler, such at gcc or llvm
2. Python 2.7
3. Python [virtualenv](https://virtualenv.readthedocs.org/en/latest/)
4. [GIT](https://git-scm.com/)
5. the [make](http://linux.die.net/man/1/make) utility

To install in a sandboxed environment, run the following commands at command line:

```
# git clone https://github.com/TESScience/FPE.git
# make -C FPE install_testsuite
```

This will take some time, since `tessfpe` depends on [numpy](http://www.numpy.org/) and [pandas](http://pandas.pydata.org/) which requires compilation.

To use the software, type:

```
# source FPE/testsuite/venv/bin/activate
```

If you are using `tcsh`, type:

```
# . FPE/testsuite/venb/bin/activate.csh
```

If for some reason you need to *reinstall* this software (for instance because there has been a revision), do the following:

```
# cd FPE
# git pull origin master
# rm -rf setup.py testsuite/venv
# make -C FPE install_testsuite
```

## Scripts

If you followed the above installation procedure, there will be a directory `FPE/testsuite/venv/bin` containing various scripts useful for testing.

We describe these tests below:

### observatory_simulator_version

This script creates a UDP socket connection to the Observatory Simulator and prints the firmware version number, provided it is turned on and connected:

Example Usage:

```
# observatory_simulator_version
Observatory Simulator Version 1.7b - Dec  3 2015 11:11:20
```

### load_wrapper

This script loads the wrapper binary for the FPGA.

It is necessary to run this script *before* taking images or gathering housekeeping data.

It first performs some diagnostics to determine if it is necessary to load the wrapper.

Example Usage:

```
# load_wrapper 6.1.5
✓ Wrapper version 6.1.5 has successfully been loaded
# load_wrapper 6.1.5
✓ Housekeeping reports sane values for reference voltages, *NOT* loading wrapper
```

### house_keeping

This script measures the housekeeping and reports it to a table via command line.

It also looks up what the reference values should be for the Observatory Simulator when available

Example Usage:

```
# house_keeping --help
usage: house_keeping [-h] [--FPE-number [N]] [--samples [N]] [--precision [N]]
                     [--channels CHANNELS [CHANNELS ...]]

Get the housekeeping data for specified parameters

optional arguments:
  -h, --help            show this help message and exit
  --FPE-number [N]      which FPE to use
  --samples [N]         number of samples to take
  --precision [N]       number of digits of precision to use when outputting
  --channels CHANNELS [CHANNELS ...]
                        channels to report (defaults to all channels)
```

```
# house_keeping --samples 20 --channels pt1000_sensor_2
Samples: 20
                 Expected    Average     STD
pt1000_sensor_2  -97.4000 C  -95.2357 C  0.0114 C
```

### sequencer_program

This script loads a sequencer program to the DHU, written in the sequencer *Domain Specific Language* (DSL).

Example Usage:

```
# sequencer_program program.fpe
Loaded program from program.fpe
```
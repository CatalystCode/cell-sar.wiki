The set of onboard software includes Yate, YateBTS, and the 
Onboard Control Program (OCP). All software is built for a 
Unix environment.

## Prerequisites

|Tool | Download|
|---|---|
| make | <https://www.gnu.org/software/make/#download>  |
| cmake | <https://cmake.org/download/> |

## Yate and YateBTS

The installation process is the same for both Yate and YateBTS. 
From each of the root directories (`bts/yate/` for Yate and 
`bts/yatebts/` for YateBTS) run the following commands. 

```
./autogen.sh
./configure
sudo make install 
```

These will install Yate and YateBTS onto the system, but Yate 
still needs to be configured. 

## Configuration

Configuration files are installed 
to `/usr/local/etc/yate/` and can be edited in-place.

Here are some important configuration files and values that should
be considered before starting up the Search and Rescue drone.

### ybts.conf

- Radio.Band
- Radio.C0
- Identity.MCC
- Identity.MNC

### sar.conf

All values. See the [wiki page](Configuration-File-(sar.conf).md) on sar.conf

## Running Yate

Yate can be launched with the `yate` command. 
There are more options than what is listed below. 
Run `yate -h` to see them all.

```
Usage: yate [options] [commands ...]
   -h, --help     Display help message (this one) and exit
   -V, --version  Display program version and exit
   -v             Verbose logging (you can use more than once)
   -q             Quieter logging (you can use more than once)
   -d             Daemonify, suppress output unless logged
   -l filename    Log to file
```

## Onboard Control Program (OCP)

To build the program, run the following commands in `ocp/`

```
mkdir build
cd build
cmake ..
make
```

Executing can be done by running `ocp/build/bin/ocp`
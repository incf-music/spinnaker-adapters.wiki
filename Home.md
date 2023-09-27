# MUSIC SpiNNaker adapters

The MUSIC Spinnaker adapters are interfaces between the "MUSIC world" and SpiNNaker hardware. They are built on top of the SpiNNaker external devices library. The adapter ```spinnmusic-in``` listens to "live output" of a SpiNNaker population and provides them in a MUSIC output port while the adapter ```spinnmusic-out``` listens to spikes from a MUSIC input port and sends them to a "spike injector" through a SpynnakerLiveSpikesConnection.

## Theory of operation

A set of MUSIC-aware applications normally runs in "elastic time". A MUSIC input port blocks until the sender has provided the data which is needed to continue simulation. On the other end, there is no limit imposed by MUSIC, other than performance bottlenecks, for how fast a simulation can run or how fast data is sent. In contrast, SpiNNaker runs synchronized to wallclock time. If spikes from SpiNNaker comes faster than the spinnmusic-in-adapter is able to buffer and send them, they are simply dropped. Thus, it is important to run the software on the MUSIC side on sufficient resources or adjust the time scale in the SpiNNaker simulation. The spinnmusic-out-adapter sends spikes to SpiNNaker synchronized to wallclock time. This means that its MUSIC input port can block the MUSIC-aware application connected to it. In the case where spikes the spikes from the MUSIC port are late compared to wallclock time, they are simply dropped. 

There are three main strategies to cope with the case where the MUSIC world is "slow":

1. Scale SpiNNaker time or make sure that the MUSIC side runs "fast enough".
2. Use buffering on the MUSIC ports to create some elasticity/slack.
3. Synchronize with SpiNNaker on regular intervals.

## Getting started

### Dependencies

This package has the following dependencies:

* The SpiNNaker external devices library

* MUSIC https://github.com/INCF/MUSIC

### Building
The build system used is GNU autotools (aclocal, autoconf, automake, libtool).

To build and install, do:

```bash
./autogen.sh # generate autotools files
./configure
make
make install
```

## Examples

For examples of communication between SpiNNaker hardware and a host,
see the subdirectory 'examples'.

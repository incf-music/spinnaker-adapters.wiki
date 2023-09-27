# MUSIC SpiNNaker adapters

The MUSIC Spinnaker adapters are interfaces between the "MUSIC world" and SpiNNaker hardware. They are built on top of the SpiNNaker external devices library. The adapter ```spinnmusic-in``` listens to "live output" of a SpiNNaker population and provides them in a MUSIC output port while the adapter ```spinnmusic-out``` listens to spikes from a MUSIC input port and send them to a "spike injector" through a SpynnakerLiveSpikesConnection.


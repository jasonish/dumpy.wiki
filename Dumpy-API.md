### /api/1/download

Parameters:

* startTime

    The start time of packets to find, no packets prior to the start time will be returned.

* endTime

    The end time of packets to find. No packets after this time will be returned.

* duration

    The amount of time in seconds after startTime to return packets for. This is an alternative to endTime.

* filter

    A PCAP filter.

* spool

    The name of the spool to retrieve packets from. If no spool is provided, the first one listed in the configuration will be used.

* filename

    The filename to be presented to the browser for a download dialog. If not provided, the name will simply be "dumpy.pcap"

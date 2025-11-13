## GPS Tracker Logs
The GPS tracker I found in the Leaf seems to only request the vehicle VIN via the OBD CAN bus interface using both an 11-bit (0x7DF) and a 29-bit (0x18DAF101) PID.

```
7DF 02 09 02 00 00 00 00 00
```

and

```
18DB33F1 02 09 02 00 00 00 00 00
```

Interestingly the Leaf never replied to either the PIDs.  However my VW ID.4 did reply and I captured the following log (included in this directory) with its VIN as a response to the 29-bit PID.

```
1749851026.823827 1R29 18DB33F1 02 09 02 00 00 00 00 00
1749851026.831945 2R29 18DAF101 03 7F 09 22 AA AA AA AA 
1749851043.824609 1R11 7DF 02 09 02 00 00 00 00 00 
1749851071.823434 1R29 18DB33F1 02 09 02 00 00 00 00 00
1749851071.832496 2R29 18DAF101 03 7F 09 22 AA AA AA AA
1749851088.824215 1R11 7DF 02 09 02 00 00 00 00 00
1749851116.824032 1R29 18DB33F1 02 09 02 00 00 00 00 00
1749851116.832182 2R29 18DAF101 10 14 49 02 01 31 56 32
1749851116.841740 1R29 18DA01F1 30 00 00 00 00 00 00 00
1749851116.843442 2R29 18DAF101 21 44 53 50 45 38 38 52
1749851116.843715 2R29 18DAF101 22 43 31 32 33 34 35 36
```

The tracker came with an OBD port extender and a 3A in-line fuse.

![GPS tracker](pictures/gps_tracker_assy.jpg)

![GPS tracker label](pictures/gps_tracker_bottom.jpg)

Construction is uninteresting except for the inclusion of a small Li-Po battery that I guess allows it to transmit notification if it is disconnected (removed from OBD power).

![GPS tracker PCB top](pictures/gps_tracker_pcb_top.jpg)

![GPS tracker PCB bottom](pictures/gps_tracker_pcb_btm.jpg)


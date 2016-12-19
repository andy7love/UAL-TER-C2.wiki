# Ideal case

The ideal case will be to use direct communication between C2 and Client using webrtc with a signaling server like this.
``````
    Signaling Server
    /             \
   /               \
Client ----------- C2 drone
   \                |
    \ -----------  UV4L Camera
``````

* Signaling server is in charge of NAT and ICE descriptions relay.
* Client is a browser.
* C2 drone has direct connection with client using WebRTC.
* UV4L camera streaming service is also connected directly with client through WebRTC.

# Current solution

As WebRTC is not working on Raspberry Pi 3 for now, we plan to have a plan 2, having a relay communication proxy on client side.
`````` 
       NAT server
       /       \
      /         \
CommRelay ----- C2 drone
   |             |
 Client ------- UV4L Camera
``````

* NAT server is like the signaling server but without ICE relay, just NAT.
* Client is a broswer without UDP direct connection capabilities, but full WebRTC capable.
* CommRelay (Communications Relay: **webrtc-datachannel-relay**) running on client's localhost, running on node with full WebRTC and UDP/TCP connections capabilities.
* C2 drone has direct connections between CommRelay using UDP/TCP connections (no WebRTC).
* UV4L camera streaming service is connected directly with client through WebRTC.
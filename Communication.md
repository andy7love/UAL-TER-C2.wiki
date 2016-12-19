# Ideal case

The ideal case will be to use direct communication between C2 and Client using webrtc with a signaling server like this.
``````
    Signaling Server
    /             \
   /               \
Client ----------- C2 drone
``````

Where signaling server is in charge of NAT and ICE descriptions relay.
And client is a browser.

# Current solution

As WebRTC is not working on Raspberry Pi 3 for now, we plan to have a plan 2, having a relay communication proxy on client side.
`````` 
       NAT server
       /       \
      /         \
CommRelay ----- C2 drone
   |
 Client
``````

Where NAT server is like the signaling server but without ICE relay, just NAT.
Client is a broswer without UDP direct connection capabilities, but full WebRTC capable.
CommRelay running on client's localhost, running on node with full WebRTC and UDP/TCP connections capabilities.
And C2 drone has direct connections between CommRelay using UDP/TCP connections (no WebRTC).
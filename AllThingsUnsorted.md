## Questions

 * What server should I use for multi-party chat? (answer below)
 * How to support all possible ways to serve clients behind NAT (UDP, TCP, 80/443)
 * What about media-gateways? Say, I want to call a VoIP phone.
 * Should I use SSL? It says this kind of protocol really needs a secure channel.
 * How do clients behind NAT reach other clients behind NAT? [answer](https://gist.github.com/mildred/b803e48801f9cdd8a4a8)
 * Preferred language? [Node.js](https://www.google.hu/amp/s/bloggeek.me/preferred-language-webrtc-development/amp/) Typescript..? No bindings.

## Ideas

 * If I use the same candidate ip when connecting, that would speed up the connection

## Notes

 * [Adapter.js](https://github.com/webrtc/adapter) is useful
 * Support for IE and Safari [[link]](https://skylink.io/plugin/)

## Topics to cover

 * Obviously, "What is WebRTC?"
 * Workarounds in unsupported applications/devices
 * Alternatives for P2P and streaming
 * Which server model is the best? (Mesh, MCU, SFU) [[link]](https://bloggeek.me/webrtc-multiparty-video-alternatives/)

## Technologies involved

 * STUN
 * TURN
 * SDP
 * DTLS
 * SRTP
 * [ICE](https://en.wikipedia.org/wiki/Interactive_Connectivity_Establishment)
 * ...

## Interesting websites

 * https://webrtc.github.io/samples/
 * https://hn.algolia.com/?query=&sort=byPopularity&prefix&page=0&dateRange=all&type=story
 * https://deepstreamhub.com/tutorials/protocols/webrtc-intro/
 * https://bloggeek.me/how-many-users-webrtc-call/
 * If you have time: https://hpbn.co/
 * https://testrtc.com/sessions-kurento-server/
 * https://dev.to/rynobax_7/creating-a-multiplayer-game-with-webrtc
 * https://webrtchacks.com/sdp-anatomy/
 * https://bloggeek.me/webrtc-rtcpeerconnection-one-per-stream/
 * https://www.netscan.co/blog/understanding-webrtc-connectivity/
 * https://addpipe.com/blog/troubleshooting-webrtc-connection-issues/
 * https://webrtchacks.com/symmetric-nat/
 * https://www.safaribooksonline.com/library/view/high-performance-browser/9781449344757/ch18.html
 * https://voidsec.com/vpn-leak/
 * https://testrtc.com/different-multiparty-video-conferencing/
 * http://webrtc-security.github.io/

## Books

## Useful presentations

 * https://www.youtube.com/watch?v=Y1mx7cx6ckI
   * covers solutions for server
   * great material for thesis as it covers practical side of hosting the server for WebRTC
 * https://www.youtube.com/watch?v=PEXnbTyygi4
   * Updates as of 2017 October
 * https://www.youtube.com/watch?v=m9QxBc0OeoI
   * On squiggle's architecture(?)
 * https://www.youtube.com/watch?v=nPnWIuAlphc
   * basic end to end app
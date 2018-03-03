Rendszer specifkáció:

- Végső alkalmazás hogy nézzen ki
    - Ne legyen perzisztens chat szoba, csak dirket vagy konferencia beszélgetések
    - Skype szerűen: csoportos beszélgetések, maximium létszámmal (5fő?)
- Amit ki kell találni:
    - User discovery: kik vannak bejelentkezve

ami itt felmerül még a user discovery kapcsán, hogy szeretnél-e user kezelést olyan szinten, hogy pl legyen-e egy usernek firend list-je, vgy mindenki mindenkit hívhat

### Main ideas
* Try to minimize communication with the server(s)
* Use all features of WebRTC
* Make effort to support communication between any client
* Always use optimal approach and back it up with proof

### Description

#### Basic application
The application (later referred to as 'app') works like a big hall of users with the ability to create conversations with them. You can only create a conversation with one user but then you two have the ability to add more users to it. 

#### Technical part (TODO-ish)
The maximum number of participants is controlled by the turn server's resources. 

1. Signaling server based on [this implementation](https://github.com/peers/peerjs-server/blob/master/lib/server.js)
2. Fire up [STUN server](http://www.stunprotocol.org)
3. Fire up [TURN server](https://github.com/coturn/coturn)
4. [Use this](https://github.com/priologic/easyrtc) at client side.

The server I have to write consists of two parts:
 * websocket connection that handles SDP exchange
 * a REST api that lists available users

The api should be connected with the websocket server in a sense that when a user picks a user-id to chat with, the websocket must know about that information when it receives the request. I either create two different servers with MQTT communication or redis IPC, or create one that handles both. I'll do the latter one.

#### Features

|||
|-|-|
|**Feature A(uthentication)1**| You need to register on the site in order to log in.|
|**Feature A2**| Reset password ability.|
|**Feature A3**| Facebook / Google auth support.|
|**Feature T(echnical)1**| Users can change their camera resolution, facing or any other ability that `getMediaDevices` supports.|
|**Feature T2**| Screen sharing.|
|**Feature T3**| Mesh sharing up to 3 participants, then switch to MCU.|

### UI plan

[Channel view](/jbebe/webrtc-thesis/blob/master/chat/docs/channel-screen.draw.io.xml)

[Main view](/jbebe/webrtc-thesis/blob/master/chat/docs/main-screen.draw.io.xml)

![https://github.com/jbebe/webrtc-thesis/blob/master/discortc/docs/discortc-1.PNG](https://github.com/jbebe/webrtc-thesis/blob/master/discortc/docs/discortc-1.PNG)

![https://github.com/jbebe/webrtc-thesis/blob/master/discortc/docs/discortc-2.PNG](https://github.com/jbebe/webrtc-thesis/blob/master/discortc/docs/discortc-2.PNG)
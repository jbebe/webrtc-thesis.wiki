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
The application (later referred to as 'app') works like Slack in the sense of having channels which is the main communication platform. It doesn't store messages, everything disappears if the user reloads the app. For the sake of simplicity, the app consists of only one root for the channels, superusers cannot create workplaces over channels, the way Slack handles them. The app first asks for the user's nickname then the channels load up. Every user has the same privilege and they can create and delete as many channels as they want. If the user enters a channel she can see the participants. 

|||
|-|-|
|**Feature M(anagement)1**| If a user created a channel (said user later referred to as 'admin'), only she can delete it.|
|**Feature M2**| A user can add other users to a shortcut list and can directly talk with them.|
|**Feature M3**| An admin can set a password on the channel.|
|**Feature M4**| An admin can edit a white and black list of users for the channel.|
|**Feature A(uthentication)1**| You need to register on the site in order to log in.|
|**Feature A2**| Reset password ability.|
|**Feature A3**| Facebook / Google auth support.|
|**Feature T(echnical)1**| Users can change their camera resolution, facing or any other ability that `getMediaDevices` supports.|
|**Feature T2**| Screen sharing.|
|**Feature T3**| Mesh sharing up to 3 participants, then switch to MCU.|


### UI plan

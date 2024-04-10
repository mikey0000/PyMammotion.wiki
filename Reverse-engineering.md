These pages contain some documentation about the reverse engineering progress.

Reverse engineering is a lot of work, so any help is appreciated. Feel free to add to this wiki.

# Tips

## Android

### Logs

The Mammotion app is, luckily, quite "chatty" in the logs. Using logcat (for example in Android Studio) and the filter `process:com.agilexrobotics` you can follow the output of the app while using it.

### Decompiling

1. Download the `.apk` (Google `download apk`) for the app ("Mammotion", `com.agilexrobotics`)
2. Go to `javadecompilers.com`, upload the APK, let it do its thing, download the result

## Protobufs

Tools to reverse engineer protobuf definitions: [protobuf-inspector](https://github.com/mildsunrise/protobuf-inspector), [pbtk](https://github.com/marin-m/pbtk)

# Communication pathways

The Luba listens on UDP port 5000 ([unknown protocol](https://github.com/mikey0000/pyluba/wiki/Unknown-protocol-on-port-5000)) and 5683 ([CoAP](https://github.com/mikey0000/pyluba/wiki/CoAP)).

So far, these communication pathways have been identified:

```mermaid
C4Context
    System(App, "App")
    System(Luba, "Luba")
    System(Mammotion, "Mammotion")
    System(AlibabaIoT, "Alibaba Cloud IoT")
    BiRel(App, Luba, "Local control", "BLE/MQTT/CoAP")
    Rel(App, Mammotion, "Login", "HTTP")
    Rel(App, Mammotion, "Manage tasks, jobs, etc.", "HTTP")
    BiRel(Luba, AlibabaIoT, "Remote control", "MQTT")
    BiRel(App, AlibabaIoT, "Remote control", "MQTT")
    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="2")
```

That is:

* The App can communicate directly with the Luba using [BLE](https://github.com/mikey0000/pyluba/wiki/BLE) (Bluetooth Low Energy)
* Additionally, the app seems to communicate with the Luba using [CoAP](https://github.com/mikey0000/pyluba/wiki/CoAP)
* When out of Bluetooth-range, it may also be possible to communicate locally using [MQTT](https://github.com/mikey0000/pyluba/wiki/MQTT) (not confirmed)
* Mammotion provides two REST APIs:
  * [`user`](https://github.com/mikey0000/pyluba/wiki/user-HTTP-API) for managing users accounts and logging in
  * [`device`](https://github.com/mikey0000/pyluba/wiki/device-HTTP-API) for managing tasks, jobs, etc.
* Finally, it is possible to control the Luba remotely using [MQTT](https://github.com/mikey0000/pyluba/wiki/MQTT) via the Alibaba Cloud

# Wiring Diagram

This wiring diagram will change from setup to setup, but the same base structure remains the same. Some builds will use a raspberry pi instead of a Jetson Nano. Some builds won't need to use 6V 20A UBECs (I need to use them since the servos I'm using have a different operating voltage than the battery I'm using).

The voltmeter/ammeter are also optional, but I personally like monitoring the robot's power usage so I can estimate runtime (and also as a rough metric of how efficient a gait is).

_Note:_ A helpful user/collaborator ([@chvmp](https://github.com/chvmp/champ)) pointed out that the diagram has both a positive and ground power rail going into the power switch. If you do this incorrectly, you could end up shorting your battery which is **not good**. My switch requires that I connect ground to a specific pin on it so that it can power the indicator LED. This note is to tell you to make sure you follow _your_ switch's specific wiring, and not necessarily mine, since it could lead to big problems.


![Wiring Diagram](https://github.com/adham-elarabawy/OpenQuadruped/blob/master/media/wiring_diagram.png)

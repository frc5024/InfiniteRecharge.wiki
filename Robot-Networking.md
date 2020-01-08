As mentioned in the [Deployment section](https://github.com/frc5024/InfiniteRecharge/wiki/Building-&-Deployment), all robot communications are done through the robot's internal network. 

This network uses the following topology:
```
                           RoboRIO
                              |
Other Wireless devices (( Robot AP
                              |
                        Network Switch
                         |         |
             Limelight --+         +-- Other Wired devices
```

The "Other Wired/Wireless devices" would be things like

 - Programmer's laptops when deploying code
 - The Laptop running DriverStation

The network uses the `10.50.24.x` address space with dynamic IP addresses assigned from `10.50.24.20` and up.

Some devices on the network have static addresses

| Device    | Address       |
| --------- | ------------- |
| Router    | `10.50.24.1`  |
| RoboRIO   | `10.50.24.2`  |
| Limelight | `10.50.24.11` |

**Note: The wireless AP's password is `raiderrobotics`**
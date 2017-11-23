Currently we're using a Hokuyo UST-20LX with Ethernet interface. In order to connect to it you need to configure your network and run the corresponding nodes.


## Network setup

### IP settings
Using an Ethernet cable connect the Hokuyo with your computer. Then, you need to find out the ID of the port in which you connected it (e.g. using ```ifconfig```).

Once you know the ID of your port, you have to set up a static IP (in the network 192.168.0.0/24) on it. The Hokuyo sensor we're using has the IP ```192.168.0.10``` configured by default. To set up the IP of your PC port, run:

```
sudo ifconfig <port_id> 192.168.0.5/24
```

The command presented above will set up the IP on the port until you disconnect/connect the Ethernet cable, or restart your computer. If you want to set the IP from startup, such that you don't need to run the command each time, add the following lines to your ```/etc/network/interfaces``` file:

```
auto <port_id>
iface <port_id> inet static
address 192.168.0.5
netmask 255.255.255.0
```

### Testing
If you want to test your setup, run:

```
ping 192.168.0.10
```

You should see an output like the following:

```
PING 192.168.0.10 (192.168.0.10) 56(84) bytes of data.
64 bytes from 192.168.0.10: icmp_seq=1 ttl=64 time=0.129 ms
64 bytes from 192.168.0.10: icmp_seq=2 ttl=64 time=0.139 ms
64 bytes from 192.168.0.10: icmp_seq=3 ttl=64 time=0.138 ms
...
```

## Hokuyo ROS node

Once you have set up 

```
roslaunch spinning_lidar_launch hokuyo_urg.launch 
```
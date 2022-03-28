* To configure RIPv2 on Cisco, you need to start by enabling RIP on the router first.

1. In the CLI tab of your router, navigate your way to the configuration mode. From the default setting, type "enable", then "config", then enter through the next prompt. You can make this step slightly faster by typing "enable config" on the first line of the command prompt.

2. Now that you are in the router configuration mode. Type in "version 2" to specify the version you want the RIP to be.

3. Now to specify the networks in RIP. In the router configuration mode, type "network" then the ip address of the network you want your router to be RIP routed to. Ex: "network 192.168.10.0"

Rinse and repeat for subsequent routers, and make sure that all networks are directly connected to eachother!
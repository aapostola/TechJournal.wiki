* In order to configure a static route you will need the following:

1. Network Address

2. Subnet Mask

3. Next Hop

* In packet tracer, go to your router's config mode, from the CLI tab.

* Now from here, you will want to be configuring the router, to do this, type "enable" then hit enter, then type "config terminal" the press enter. If you see RouterName(config)#, you know that you are now able to configure the router.

* The command we use to set up static routes is "ip route". This will tell the router that packets that come from the mentioned network address should go to the next hop.

* For example, lets say I typed R1(config)#ip route 192.168.10.0 255.255.255.0 10.10.10.2. for the router, I told the router that packets that come from 192.168.10.0 with the subnet 255.255.255.0 should be sent to 10.10.10.2.

* Once you type that in, thats it! Rinse and repeat for as many static routes as needed. 
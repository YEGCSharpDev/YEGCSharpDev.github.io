+++
title = "The Annals of Trusting Gemini Blindly AKA Locked Out Of Flint2"
date = "2026-12-05"
slug = "flint2-lock-out"
+++
## Problem Statement
Flint 2 had a router update for 4.11.3. I wanted to apply it when the household was asleep. Saturday morning sounded like a good idea in my head and the router update itself went smooth, but TrueNAS stopped responding almost immediately after the update. I noticed that the LAN1 port which is where TrueNAS is connected through an unmanaged switch, was mapped to IoT network which is probably something the update caused. So I opened a session with gemini and blindly copied the commands it gave without thinking. What could go wrong, right?

## Event Log


### Disaster in 4

- I notice the subnet being wrong and ask gemini, how we get those two devices (technically one device, two NICs) back to old subnet.
![](locking-out-of-flint2-1lxkqxtn.png)

### Disaster in 3

- Gemini asks to check if lan1 is bridged to the iot network and yes it is the case.
![](locking-out-of-flint2-s9chcevk.png)

### Disaster in 2

- I switch the lan1 bridge off on br-iot and then attach it back to br-lan, before applying changes, ask gemini if the diffs look good.
![](locking-out-of-flint2-vd1ehyt5.png)

### Disaster in 1

- Upon applying the changes, openwrt returns an error saying applying those changes make the router unreachable. I ask gemini, it says, dont worry about it, apply it unchecked. This is the biggest mistake of this morning from me.
![](locking-out-of-flint2-fyhscp59.png)

### Disaster

- Wifi disconnects, lan ports stop working, I am completely kicked out. Gemini confirms its the vlan_filtering delete step that has kicked me out completely.

- One good thing in this whole humbug is that IoT network was up. It was untouched so I still had network access but very restricted access because thats how IoT is set up.

### Panick in 1

- Since the lan ports are also not working, there is no way for me to ssh or connect to the admin tab. Gemini suggested openwrt routers have a failsafe which opens `192.168.1.1` temporarily, which can let me root in and edit network interface directly.

### Panick

- Flint2 doesnt allow the failsafe that openwrt routers generally allow so at this point I am truly locked out with no way to undo the changes or fix the issue.

- Gemini suggests there is no other way than to reset the router to factory settings, which is a no-go to me, there are a ton of customizations I have done on the router which will be lost (aaaaand I dont have a backup).

- At this point I go make some tea and think about what to do.

### Clarity AKA Stop Blindly Trusting Clankers

- Factory reset is a no-go and at this point trusting Gemini blindly has backfired spectacularly.

- I remember the router has tailscale module installed. I go back to the desktop, install tailscale on it, authenticate and list tailscale devices and voila! router is accessible through SSH!
![](locking-out-of-flint2-kgz5zzpb.png)

- SSH works through tailscale IP, `/etc/init.d/network` is now fixed, commited and restarted.

- Wifi is back, Lan ports are back and subnet is back for Lan1 port.

![](locking-out-of-flint2-8v15sbi2.png)

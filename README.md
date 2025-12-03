CCNA Day 6- 7 MAC Address Tables, ARP, and Switch Forwarding Behavior







📌 Overview

This journal entry documents what I learned today while studying for the CCNA.
The focus was understanding:

How ARP works when devices have empty ARP tables

How switches behave with empty MAC address tables

How ICMP traffic flows through a simple LAN

How to verify forwarding behavior using Packet Tracer Simulation Mode

How to inspect and clear MAC tables using Cisco CLI

🖧 Network Topology
          +-------------+          +-------------+
          |   Switch 1  |----------|   Switch 2  |
          +------+------+          +------+------+
                 |                        |
       ----------                         ----------
       |                                           |
   +---+---+                                   +---+---+
   | PC1   |                                   | PC3   |
   +-------+                                   +-------+
           \                                   /
            \                                 /
             \                               /
              \                             /
               \                           /
                \                         /
                 \                       /
                   +-------+
                   | PC2   |
                   +-------+


All devices begin with:

Empty MAC address tables on both switches

Empty ARP tables on all PCs

🧠 What I Learned Today
1️⃣ What happens when PC1 pings PC3 (with empty ARP & MAC tables)?
Step 1 — PC1 performs ARP

PC1 doesn’t know PC3’s MAC, so it sends:

ARP Request: "Who has 192.168.x.x? Tell PC1"

Who receives the ARP Request?

Switch 1 floods it out all ports except the ingress

The broadcast continues to Switch 2

PC2 and PC3 both receive it

Step 2 — PC3 responds

PC3 sends an ARP Reply (unicast):

192.168.x.x is at <MAC_OF_PC3>


Switches learn:

PC3's MAC address → interface it came in on

Later, PC1's MAC address → interface the reply returns on

Step 3 — ICMP Echo (ping) begins

Now that ARP is complete:

PC1 sends ICMP Echo Request → forwarded unicast

PC3 sends ICMP Echo Reply → forwarded unicast back

Switches now forward based on their populated MAC tables, not flooding.

🧪 2️⃣ Verification in Packet Tracer (Simulation Mode)

I used Simulation Mode to visually inspect each packet:

Frame Type	Broadcast	Unicast	Receivers
ARP Request	✅ Yes	❌ No	All devices
ARP Reply	❌ No	✅ Yes	Toward PC1 only
ICMP Echo Request	❌ No	✅ Yes	PC3
ICMP Echo Reply	❌ No	✅ Yes	PC1
📘 3️⃣ Generating Traffic to Populate MAC Tables

To allow switches to fully learn MACs, I pinged between all PCs:

PC1 ↔ PC2  
PC2 ↔ PC3  
PC1 ↔ PC3


This ensured every MAC address appeared in each switch’s CAM table.

🔍 4️⃣ Inspecting MAC Addresses Using Cisco Commands

On each switch:

show mac address-table
show mac address-table dynamic
show arp


This showed:

MAC → Interface mappings

Dynamic learning entries

ARP resolution for all PCs

🧹 5️⃣ Clearing the MAC Table

To reset switch learning behavior:

clear mac address-table dynamic


After clearing, switches again flooded unknown frames—confirming how learning resets.

📚 Key Takeaways

✔ ARP Requests are broadcast; ARP Replies are unicast
✔ Switches flood unknown unicast frames when their MAC tables are empty
✔ Simulation Mode is invaluable for visualizing frame flow
✔ Switches dynamically learn MAC addresses based on the source of incoming frames
✔ Clearing the CAM table resets the learning process

<img width="762" height="506" alt="Screenshot 2025-12-03 at 1 06 58 PM" src="https://github.com/user-attachments/assets/be86cdd8-7e44-4c82-8729-107ee7192b0d" />

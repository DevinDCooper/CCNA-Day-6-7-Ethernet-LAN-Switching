CCNA Day 6- 7 MAC Address Tables, ARP, and Switch Forwarding Behavior







                   192.168.1.0/24  (Same LAN)

              PC1 (.1)                     PC3 (.3)
               | F0/1                       | F0/1
               |                            |
             +-------+     G0/1     +-------+
             | SW1   |--------------| SW2   |
             +-------+              +-------+
               | F0/2                 | F0/2
               |                      |
              PC2 (.2)               PC4 (.4)


Important details based on the actual diagram:

All PCs are on the same subnet (192.168.1.0/24)

SW1 uplinks to SW2 via G0/1 → G0/1

PC1 & PC2 connect to SW1

PC3 & PC4 connect to SW2

All switches start with empty MAC address tables

All PCs start with empty ARP tables

🧠 What I Learned Today
1️⃣ When PC1 pings PC3, what messages are sent and who receives them?

Since both devices start with empty ARP tables and empty MAC tables, the following sequence occurs:

🔹 Step 1 — PC1 needs PC3’s MAC address

PC1 tries to ping 192.168.1.3 (PC3), but it does not know PC3’s MAC address.

PC1 sends an ARP Request (Broadcast):
Who has 192.168.1.3? Tell 192.168.1.1

ARP Request travels like this:
Device	Behavior
SW1	Floods ARP Request out F0/2 and G0/1 (all ports except incoming)
PC2	Receives it (ignores; not its IP)
SW2	Floods ARP Request out F0/1 and F0/2
PC3	Receives it (this is its IP)
PC4	Receives it (ignores; not its IP)

All PCs (PC1, PC2, PC3, PC4) receive the ARP Request.

🔹 Step 2 — PC3 replies with a Unicast ARP Reply

PC3 sends:

192.168.1.3 is at <MAC-PC3>

ARP Reply travels back unicast:
Hop	Behavior
PC3 → SW2	Switch learns MAC-PC3 on F0/1
SW2 → SW1	Forwards out G0/1 (knows destination is unknown → still floods direction of SW1)
SW1 → PC1	Switch learns MAC-PC1 on F0/1, and forwards the reply to PC1


🔹 Step 3 — ICMP Ping Begins

Now both devices have ARP entries:

PC1 knows PC3’s MAC

PC3 knows PC1’s MAC

ICMP Echo Request (PC1 → PC3)
→ SW1 forwards based on learned MAC
→ SW2 forwards based on learned MAC
→ PC3 responds with ICMP Echo Reply

This section verifies that once MAC tables and ARP tables are populated:

Switches use unicast forwarding

No more broadcasts occur for this flow

🧪 2️⃣ Packet Tracer Simulation Mode Verification

Using simulation mode, I observed:

Message Type	Broadcast?	Recipients
ARP Request	✅ Yes	PC1, PC2, PC3, PC4
ARP Reply	❌ No (Unicast)	PC1 only
ICMP Echo Request	❌ No	PC3
ICMP Echo Reply	❌ No	PC1
📘 3️⃣ Generating Traffic to Populate MAC Tables

I pinged between:

PC1 ↔ PC2

PC1 ↔ PC3

PC2 ↔ PC4

PC3 ↔ PC4

This allowed:

SW1 to learn MACs of PC1 and PC2

SW2 to learn MACs of PC3 and PC4

Both switches to learn each other’s MACs over G0/1

🔍 4️⃣ Identifying MAC Addresses Using 'show' Commands

On both switches:

show mac address-table
show mac address-table dynamic
show arp


Findings:

MAC addresses appear mapped to correct ports

SW1 learns PC1 on F0/1, PC2 on F0/2, and SW2 on G0/1

SW2 learns PC3 on F0/1, PC4 on F0/2, and SW1 on G0/1

🧹 5️⃣ Clearing MAC Address Tables

To reset learning:

clear mac address-table dynamic


Result:

Both switches return to unknown unicast flooding

ARP Requests broadcast again on next ping

MAC learning restarts from scratch

📚 Key Takeaways

✔ ARP Requests are broadcast to all devices
✔ ARP Replies are unicast to the requester
✔ Switches learn MAC addresses based on source frames, not destinations
✔ ICMP uses unicast forwarding once ARP is resolved
✔ Clearing the MAC table allows you to observe the initial flooding behavior again
✔ Simulation Mode in Packet Tracer is perfect for visualizing frame-by-frame traffic

<img width="762" height="506" alt="Screenshot 2025-12-03 at 1 06 58 PM" src="https://github.com/user-attachments/assets/be86cdd8-7e44-4c82-8729-107ee7192b0d" />

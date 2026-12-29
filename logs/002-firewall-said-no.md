# Lab Log #002: Who can really reach my monitoring dashboard?
Date: Dec 29, 2026   Area: security

**Goal:** Find out which machines on my network can open my monitoring dashboard, and whether the firewall agrees.

**Why it matters:** Ports published by Docker can skip the firewall, so the rules can look right and still not block anything.

**What I did:**
1. On the server, I listed the listening ports. The dashboard's port was open on every address (`0.0.0.0`), not only to the server itself.
2. I read the firewall rules. The firewall was on, incoming and routed traffic were denied by default, and no rule let anyone in to that port.
3. From a laptop on my home network, I asked for the page with `curl`. It loaded.
4. I checked which program held the port. It was `docker-proxy`, so Docker had published it.
5. From a second server, I tried the same page and was refused right away. That server's own firewall rejects outgoing traffic to my home network unless a rule allows it, and none covered this port.
6. I read Docker's own firewall rules on the server. One forwards the port to the dashboard's container whichever of the server's addresses is used, and another accepts that traffic from anyone. The firewall's status page shows neither.
7. I tried my home's public address and the same port from my phone on cell data. It didn't load.

**Proof:** The firewall's default was `deny (incoming)` with no allow rule for the port, but the laptop still got the dashboard's full page. The port check showed `docker-proxy` listening on `0.0.0.0`, and Docker's rules had a `DNAT` and an `ACCEPT` for the port, open to any source. (Addresses removed.)

**What I got wrong first:** I took a 404 to mean the laptop couldn't get in. I had sent a POST instead of a normal request, and a 404 is still an answer from the dashboard. I also took the second server's failure to mean the dashboard was protected, when that server was blocking itself.

**What that means:** The dashboard was open to my home network, not to the internet on that port. I normally open it from one computer, and it isn't the laptop I tested with.

**What I didn't check:** I only tried one port from outside, and I didn't test IPv6 on my home network. The server showed no public IPv6 address.

**Lesson:** Firewall rules show what I meant to happen. Only a test from another machine shows what does happen, and I have to know whether that machine is allowed to ask.

**Help I had:** I ran every test myself, using the man pages and help screens. I used Claude to explain the network, give me some of the commands, explain the output and correct my reading of the results. Claude wrote this up from my terminal output.

**Next:** Lab Log #003, locking the dashboard to one device.

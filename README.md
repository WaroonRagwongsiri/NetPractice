***This project has been created as part of the 42 curriculum by waragwon***

# Net Practice

## Description
**NetPractice** is a 42 networking project introducing the basics of TCP/IP addressing, subnet masks, switches, routers, routing tables, and default gateways. The goal is to fix **10 simulated small-scale networks** (Levels 1–10) in a browser-based training interface so all target devices can communicate.

What you should know:
- Devices on the same link or switch must be in the same subnet with unique IPs (no network or broadcast addresses).
- Router interfaces cannot overlap - each interface needs its own subnet.
- Route network addresses must sit on a valid CIDR block boundary (`ip & mask`), and IPs must fit inside any locked prefix.
- Traffic needs a route both ways (forward and return), while directly connected subnets don't need static routes.
- The Internet node does not allow a default route (`0.0.0.0/0`) or private IPs (`10/8`, `172.16/12`, `192.168/16`).

## Instructions
1. Download and extract the NetPractice archive from the intranet, then launch it with `./run.sh` (or run `python3 -m http.server 49242` and open `http://localhost:49242`).
2. Enter your 42 login (`waragwon`) in the **Training** tab to load your personal levels (or use **Evaluation** for random levels).
3. Edit the unshaded fields, click **Check again** to verify, and click **Get my config** to export each level before moving to the next.
4. **Submission:** Place all **10 exported configuration files** (`level1.json`–`level10.json`, one per level) at the root of the Git repository.

## Resources

- [Subnet Mask](https://youtu.be/s_Ntt6eTn94?si=8VhoBdO6PUyAo3gv)
- [Default Gateway](https://youtu.be/pCcJFdYNamc?si=qHUJZ14FqTLYzAmh)
- [ARP](https://youtu.be/cn8Zxh9bPio?si=M4-M3_UM5eSwrmCU)
- [Mac Address](https://youtu.be/TIiQiw7fpsU?si=WP_apfWpHu3yu7jc)
- [Public vs Private IP](https://youtu.be/po8ZFG0Xc4Q?si=jCRzPg9g2y4DlxNB)
- [TCP/IP](https://youtu.be/PpsEaqJV_A0?si=b7Yz5hths1lYR3Ic)
- [OSI](https://youtu.be/Ilk7UXzV_Qc?si=Cr0Uw7BZvQM4rrwn)
- [Router vs Switch](https://youtu.be/1z0ULvg_pW8?si=EwQvKfyZELzy-0ET)
- [Subnet 2](https://youtu.be/cYQOMifDlKI?si=1h25zm_vl_cCk0si) (Very Good Video)
- [What is a Subnet? (Cloudflare)](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)
- [What is Routing? (Cloudflare)](https://www.cloudflare.com/learning/network-layer/what-is-routing/)
- [CIDR & Route Aggregation — RFC 4632](https://datatracker.ietf.org/doc/html/rfc4632)
- [Private IPv4 Address Allocation — RFC 1918](https://datatracker.ietf.org/doc/html/rfc1918)
- [IPv4 Subnetting Practice (SubnetIPv4)](https://subnetipv4.com)
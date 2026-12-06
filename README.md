***This project has been created as part of the 42 curriculum by waragwon***

# Net Practice

## Description
> Yap

## Instructions
> Yap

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

## Topics
Networking topics to learn for all 10 levels:
1. IPv4 addresses — 4 octets, 0–255, dotted decimal, binary representation
2. Subnet masks / CIDR — /8 /16 /24 /25 /26 /27 /28 /30, dotted vs slash notation, contiguous masks only
3. Network vs host vs broadcast addresses — ip & mask, first and last address of a block, why .0 and .255 (or the block's equivalent) are unusable
4. Subnet membership test — (ip1 & mask) == (ip2 & mask)
5. Private IP ranges — 10/8, 172.16/12, 192.168/16, and why they can't cross the Internet node
6. Special addresses — loopback 127/8, 0.0.0.0, 8.8.8.8 as "the Internet", 255.255.255.255
7. LAN vs WAN / host vs router vs switch vs Internet — what each device forwards and how
8. Switch behavior — one broadcast domain, floods frames, all ports same subnet
9. Router behavior — one subnet per interface, forwards between subnets, needs an IP on each side
10. Default gateway — what it is, must be an IP in a directly connected subnet, must be the router's own interface IP
11. Routing tables — destination network + gateway, longest/first match, order matters (first match wins)
12. Static routes — how to route to a remote LAN via the next-hop router
13. Default route — 0.0.0.0/0 / default, where it's valid and where it isn't (not on the Internet node)
14. Packet path tracing — source → gateway → next router → destination, and the reverse path
15. Bidirectional reachability — both directions must be configured and routed
16. IP conflict / duplicate address detection — why two hosts can't share the destination IP
17. Overlapping subnets on one router — why two interfaces must be in different subnets
18. Broadcast domain boundaries — which devices split them / don't
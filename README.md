# GaryTech

My personal site, showing my home lab work in networking, systems and security.

**Live site:** https://garytech64.github.io

## What's covered
- Cisco routing and switching in GNS3 (OSPF, VLANs, STP, EtherChannel, ACLs, SSH)
- Sophos Firewall
- Ubuntu and Apache web hosting
- SQL Server and IIS troubleshooting
- Local AI with Ollama

## Files
- `index.html` - home page
- `labs.html` - lab projects

## Troubleshooting example
A page took 140 seconds to load. I traced it to a snap auto-update filling a slow
virtual router link, using ping, interface counters, NetFlow and ss.
After stopping the update, it loaded in under a second.

# Piraíba

**Piraíba** (a species of catfish native to the Amazon) is a real-time, strictly passive, on-device Android network packet capture, protocol dissector, and `.pcap` analyzer powered by a local `VpnService`—with no root required, no remote VPN servers, no ads, and zero telemetry.

## Features

- **Passive Local Capture (No Root):** Creates a local on-device TUN loopback interface (`tun0`) via Android `VpnService` to passively inspect IPv4 TCP and UDP packets while forwarding live traffic directly to its destination.
- **Protocol Dissection & Payload Inspection:** Dissects IP, TCP, UDP, DNS, HTTP, TLS (including SNI), ARP, mDNS, and SSDP with structured protocol field trees and raw Hex/ASCII payload views.
- **Wireshark-Style Display Filters:** Filter live or imported captures with expressions such as `tls && port == 443`, `ip.addr == 8.8.8.8`, `dns`, `mdns`, `ssdp`, `arp`, or `payload contains "..."`.
- **Conversation Streams & Analytics:** Group 5-tuple TCP/UDP flows with per-direction byte counters, reassembled stream views, protocol breakdowns, top hosts, and live throughput telemetry.
- **Configurable Local Alerts:** Set local thresholds for high TCP handshake latency, watched or allowlisted remote ports, and traffic spikes.
- **Standard `.pcap` Import & Export:** Open existing `.pcap` files or save and share standard libpcap captures compatible with desktop analyzers such as Wireshark and `tcpdump`.
- **Optional LAN & Root Sandbox:** Passively listen to local Wi-Fi multicast discovery traffic (mDNS, SSDP, LLMNR, WS-Discovery) using `WifiManager.MulticastLock`, or stream raw frames via pre-existing `su` + `tcpdump` on user-rooted devices.

## Privacy & Responsible Use

Piraíba operates **100% on-device**. Captured traffic stays in local memory (a bounded 4,000-packet ring buffer) and is written or shared only when you explicitly export a `.pcap` file. Piraíba is intended strictly for lawful diagnostics and inspection of devices and networks that you own or have explicit authorization to monitor.

## Legal & Documentation

- **[Terms of Service](./TERMS_OF_SERVICE.md)** ([Web version](./terms.html))
- **[Privacy Policy](./PRIVACY_POLICY.md) & [MIT License](./LICENSE)** ([Web version](./privacy.html))

## Contact

Developed by Nicolas H. Cafaldo (`dev.cafaldo@gmail.com`)  
Application ID: `com.aistudio.wiretrace.kqxmtb`

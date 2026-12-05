# Terms of Service for Piraíba

**Effective Date:** December 5, 2026  
**Developer:** Nicolas H. Cafaldo (`dev.cafaldo@gmail.com`)  
**Application ID:** `com.aistudio.wiretrace.kqxmtb`  
**License:** MIT License

## 1. Acceptance of Terms

By downloading, installing, accessing, or using **Piraíba** (the "Application"), you agree to be bound by these Terms of Service ("Terms"). If you do not agree to these Terms, do not install or use the Application.

## 2. Description of the Application

Piraíba is an on-device Android network diagnostics utility for passive packet capture, protocol dissection, stream inspection, alert monitoring, and standard `.pcap` file import and export:

- **Local `VpnService` Capture:** Creates a local, on-device TUN loopback interface (`tun0`) to inspect IPv4 TCP, UDP, DNS, HTTP, and TLS traffic without root. Piraíba does **not** operate a remote VPN server and does not provide traffic anonymization or external VPN encryption.
- **Optional LAN Multicast Listener:** Passively listens for local Wi-Fi multicast/broadcast discovery protocols (mDNS, SSDP, LLMNR, WS-Discovery) when explicitly enabled.
- **Optional Root Sandbox:** On user-rooted devices only, interfaces with the user's pre-existing `su` and `tcpdump` binaries when explicitly initiated by the user.

## 3. Authorized & Lawful Use Only

You agree to use Piraíba **strictly for lawful network diagnostics, troubleshooting, security research, and educational inspection** on devices and networks that you own or have explicit, documented authorization to monitor.

You agree **not** to use the Application to:

- Intercept, inspect, record, or capture communications on any device or network without lawful authority and consent.
- Violate any local, state, federal, or international wiretapping, computer fraud, data protection, or privacy laws.
- Violate any employer, school, ISP, or network acceptable-use policies.

## 4. Sole User Responsibility & No Developer Liability

- **You Are Solely Responsible:** You assume full legal, ethical, and technical responsibility for how you use Piraíba and for what data you capture, inspect, store, export, or share (including any `.pcap` files).
- **No Responsibility for User Actions:** The developer (**Nicolas H. Cafaldo**) has no access to your device or captured data and is **not responsible or liable** for how or what you do with the Application, nor for any consequences resulting from your capture, storage, disclosure, or misuse of network traffic.

## 5. Device, Network & Root Risks

- Local packet forwarding over Android's `VpnService` may affect network latency, battery usage, or compatibility with other VPN apps (Android permits only one active VPN at a time).
- Enabling optional root capture (`su` + `tcpdump`) is entirely at your own risk and may affect system stability or warranty on rooted devices. Piraíba does not root devices or bundle/download external binaries.

## 6. Eligibility

Piraíba is a technical diagnostics tool intended for users aged **18 years or older** and is not directed at children under 13.

## 7. Open-Source License

Piraíba is released under the **MIT License**. Your rights to use, copy, modify, merge, publish, distribute, sublicense, or sell copies of the software are governed by the MIT License included in the repository (`LICENSE`) and on the [Privacy Policy & License](./privacy.html#license) page.

## 8. Disclaimer of Warranties

THE APPLICATION IS PROVIDED **"AS IS"**, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY, AVAILABILITY, AND NON-INFRINGEMENT.

## 9. Limitation of Liability

IN NO EVENT SHALL THE DEVELOPER, AUTHORS, OR COPYRIGHT HOLDERS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES, OR ANY CLAIM, DAMAGES, OR OTHER LIABILITY—WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE—ARISING FROM, OUT OF, OR IN CONNECTION WITH THE APPLICATION OR YOUR USE OR MISUSE OF THE APPLICATION.

## 10. Privacy

Piraíba operates 100% on-device and collects zero personal data, analytics, or telemetry. Please review the [Privacy Policy & License](./privacy.html) for full details.

## 11. Changes to These Terms

These Terms may be updated from time to time. Continued use of the Application after updated Terms are published constitutes acceptance of the revised Terms.

## 12. Contact

Questions regarding these Terms may be directed to:  
`dev.cafaldo@gmail.com`

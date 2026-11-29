# 🌐 Networking: 200 Interview Questions (Basics → Scenarios)

> These follow commonly reported question patterns; they are **typical questions, not verified transcripts**. 🔥 = very frequently asked.
> 🟢 1–50 Basics · 🟡 51–110 Intermediate · 🟠 111–150 Advanced/Cloud · 🔴 151–200 Scenarios & troubleshooting.

---

## 🟢 Basics (1–50)

1. 🔥 **OSI model layers?** 7 Application, 6 Presentation, 5 Session, 4 Transport, 3 Network, 2 Data Link, 1 Physical.
2. **TCP/IP model?** Application, Transport, Internet, Link.
3. **Examples per layer?** L7 HTTP/DNS, L4 TCP/UDP, L3 IP/ICMP, L2 Ethernet/ARP/MAC, L1 cables and signals.
4. 🔥 **TCP vs UDP?** TCP is connection-oriented, reliable, ordered, flow- and congestion-controlled. UDP is connectionless and fast with no guarantees (DNS, VoIP, streaming, QUIC).
5. 🔥 **TCP three-way handshake?** SYN → SYN-ACK → ACK.
6. **TCP connection teardown?** FIN → ACK → FIN → ACK (four-way). The active closer enters TIME_WAIT.
7. **What is an IP address?** A logical L3 address. IPv4 is 32-bit, IPv6 is 128-bit.
8. **Public vs private IP ranges?** Private ranges (RFC1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
9. **What is a MAC address?** A 48-bit L2 hardware address.
10. **What is ARP?** Resolves an IP address to a MAC address on the local network.
11. 🔥 **What is a subnet / CIDR?** A range of IPs written `IP/prefix`. The number of addresses is 2^(32−prefix).
12. **How many IPs in /24, /16, /28, /32?** 256, 65,536, 16, 1.
13. **Subnet mask for /24?** 255.255.255.0.
14. **Network and broadcast address?** The first and last addresses of a subnet (not assignable in classic IPv4).
15. **What is a default gateway?** The router address used for traffic going to other networks.
16. **What is a router vs switch vs hub?** A router works at L3 between networks. A switch works at L2 within a LAN using MACs. A hub is L1 and floods every port.
17. **What is NAT?** Translates private IPs to public ones (and back). PAT/masquerade lets many hosts share one IP.
18. 🔥 **What is DNS?** Translates names to IPs. It's a hierarchical, distributed system.
19. **DNS record types?** A, AAAA, CNAME, MX, TXT, NS, SOA, PTR, SRV, CAA.
20. **CNAME vs A record?** A maps a name to an IP. CNAME is an alias to another name and can't be used at the zone apex.
21. **What is TTL in DNS?** How long resolvers cache a record.
22. **What is DHCP?** Automatically assigns IP, gateway and DNS settings (DORA: Discover, Offer, Request, Ack).
23. 🔥 **Common ports?** 22 SSH, 25 SMTP, 53 DNS, 80 HTTP, 443 HTTPS, 3306 MySQL, 5432 Postgres, 6379 Redis, 27017 MongoDB, 3389 RDP, 123 NTP, 389/636 LDAP, 9092 Kafka.
24. **What is HTTP?** The stateless L7 request/response protocol of the web.
25. **HTTP methods?** GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS.
26. 🔥 **HTTP status classes?** 1xx informational, 2xx success, 3xx redirect, 4xx client error, 5xx server error.
27. **Key status codes?** 200, 201, 204, 301, 302, 304, 400, 401, 403, 404, 405, 409, 429, 500, 502, 503, 504.
28. **401 vs 403?** 401: not authenticated. 403: authenticated but not allowed.
29. **502 vs 503 vs 504?** 502: bad response from upstream. 503: service unavailable (no healthy backends or overloaded). 504: upstream timed out.
30. **HTTP vs HTTPS?** HTTPS is HTTP over TLS: encrypted, integrity-protected, authenticated.
31. **What is TLS?** The cryptographic protocol securing connections. Its predecessor was SSL.
32. **What is a certificate?** It binds a public key to a domain, signed by a CA.
33. **What is a firewall?** It filters traffic by rules (IP, port, protocol, state).
34. **Stateful vs stateless firewall?** Stateful tracks connections and allows return traffic automatically. Stateless evaluates each packet on its own.
35. **What is a load balancer?** Distributes traffic across backends for scale and availability.
36. **What is a proxy vs reverse proxy?** A forward proxy acts for clients. A reverse proxy (nginx, ALB) acts for servers.
37. **What is a VPN?** An encrypted tunnel over a public network.
38. **What is ICMP?** Control messages: ping, traceroute, unreachable.
39. **What does ping test?** ICMP echo reachability and RTT. It may be blocked even when the service works.
40. **What does traceroute do?** Shows the hops by increasing TTL.
41. **What is latency vs bandwidth vs throughput?** Delay; maximum capacity; actual achieved rate.
42. **What is packet loss and jitter?** Dropped packets; variation in latency.
43. **What is MTU?** The maximum packet size (1500 on Ethernet; 9001 jumbo frames inside AWS VPCs).
44. **What is a VLAN?** An L2 network segmentation on shared switches.
45. **What is a CDN?** Edge caches near users that reduce latency and origin load.
46. **What is IPv6 and why?** 128-bit addresses that solve exhaustion. No NAT needed. Format `2001:db8::1`.
47. **What is localhost / loopback?** `127.0.0.1` / `::1`.
48. **What is 0.0.0.0?** As a bind address: all interfaces. In a route: the default route.
49. **What is a socket?** An IP + port + protocol endpoint.
50. **Tools for networking?** ping, traceroute/mtr, dig/nslookup, curl, nc, ss/netstat, tcpdump, ip, telnet, openssl s_client.

## 🟡 Intermediate (51–110)

51. 🔥 **What happens when you type a URL in the browser?** Browser cache → DNS resolution (browser, OS, resolver, root, TLD, authoritative) → TCP handshake → TLS handshake → HTTP request → (CDN/LB → app → DB) → response → render, loading more resources.
52. **Recursive vs iterative DNS?** The resolver does the recursive work for the client, asking root → TLD → authoritative servers iteratively.
53. **Authoritative vs recursive server?** Authoritative holds the zone (Route 53). Recursive resolves and caches (8.8.8.8, VPC resolver).
54. **DNS over UDP or TCP?** UDP 53 normally. TCP for large responses and zone transfers.
55. **Negative caching?** NXDOMAIN answers are cached based on the SOA minimum TTL.
56. **DNS propagation delay?** Cached old records until their TTL expires. Lower the TTL before migrations.
57. **Split-horizon DNS?** Different answers for internal and external clients (Route 53 private and public zones).
58. 🔥 **TLS handshake (1.2 vs 1.3)?** ClientHello (ciphers, SNI) → ServerHello + certificate → key exchange (ECDHE) → Finished. TLS 1.3 needs one round trip (0-RTT for resumption) and removed weak ciphers.
59. **Symmetric vs asymmetric encryption in TLS?** Asymmetric is used to agree a key and authenticate. Symmetric (AES-GCM) encrypts the bulk data.
60. **Certificate chain?** Leaf → intermediate → root CA (in the trust store). Servers must send the intermediates.
61. **SNI?** Server Name Indication: the hostname in the ClientHello lets one IP serve many certificates.
62. **mTLS?** Both client and server present certificates. Used for service-to-service authentication.
63. **HSTS?** A header that forces browsers to use HTTPS.
64. **HTTP/1.1 vs HTTP/2 vs HTTP/3?** HTTP/1.1 sends requests one after another per connection. HTTP/2 multiplexes binary streams over one TCP connection. HTTP/3 runs over QUIC (UDP), which avoids TCP head-of-line blocking.
65. **Keep-alive?** Reuses TCP connections across requests.
66. **Cookies vs tokens?** Cookies are sent automatically by browsers. Bearer tokens (JWT) go in the Authorization header.
67. **CORS?** A browser policy for cross-origin requests. The server responds with `Access-Control-Allow-Origin`.
68. **WebSockets?** Full-duplex communication over a single upgraded HTTP connection.
69. **gRPC?** HTTP/2 + protobuf RPC: fast, streaming, strongly typed.
70. **REST principles?** Resources, stateless, standard methods and status codes, idempotency.
71. **Idempotent methods?** GET, PUT, DELETE, HEAD. POST isn't.
72. **Caching headers?** `Cache-Control: max-age, no-store, private`, `ETag`/`If-None-Match` → 304.
73. 🔥 **L4 vs L7 load balancing?** L4 routes on IP and port (fast, protocol-agnostic). L7 inspects HTTP (path, host, headers, cookies) and can terminate TLS.
74. **Load balancing algorithms?** Round robin, least connections, weighted, IP hash, least outstanding requests.
75. **Health checks?** Active probes that remove unhealthy backends.
76. **Session persistence?** Sticky cookies or source-IP affinity.
77. **TLS termination vs passthrough?** Terminate at the LB to inspect and route, or pass through end-to-end encrypted traffic (NLB TCP).
78. **X-Forwarded-For?** A header carrying the original client IP through proxies.
79. **Proxy protocol?** Passes client IP info at L4 (NLB → nginx).
80. **Anycast?** The same IP is announced from many locations, and routing sends users to the nearest one (DNS roots, CloudFront, Global Accelerator).
81. **BGP?** The routing protocol of the internet between autonomous systems. Used with Direct Connect.
82. **Static vs dynamic routing?** Manual routes vs protocols (BGP, OSPF).
83. **Longest prefix match?** The most specific route wins (`/24` beats `/16`).
84. **Subnetting exercise: split 10.0.0.0/16 into /24s?** 256 subnets: 10.0.0.0/24 … 10.0.255.0/24.
85. **Subnetting: how many /26 in a /24?** 4 subnets of 64 addresses.
86. **Supernetting / route summarization?** Combining routes, e.g. 10.0.0.0/24 + 10.0.1.0/24 = 10.0.0.0/23.
87. **IPv6 types?** Global unicast, link-local (fe80::/10), unique local (fc00::/7), multicast. There's no broadcast.
88. **Dual-stack?** Running IPv4 and IPv6 together.
89. **NAT types?** SNAT (source), DNAT (destination, port forwarding), PAT.
90. **Why NAT breaks some protocols?** Embedded IPs (FTP, SIP) and inbound connections. Needs ALGs or traversal.
91. **Ephemeral ports?** Client source ports (Linux 32768–60999; AWS NACL guidance 1024–65535).
92. **TCP window and congestion control?** Flow control by the receiver's window. Congestion control (Cubic, BBR) adapts the sending rate.
93. **TCP retransmission?** Lost segments are resent after a timeout or duplicate ACKs.
94. **SYN flood?** A DDoS that exhausts half-open connections. Mitigate with SYN cookies, or a cloud service like AWS Shield.
95. **TIME_WAIT purpose?** Ensures late packets don't corrupt new connections. Lasts 2×MSL.
96. **Nagle's algorithm?** Batches small packets. Disable it with `TCP_NODELAY` for latency-sensitive traffic.
97. **What is a reverse DNS (PTR) record?** IP → name. Used by mail servers and logging.
98. **Email DNS records?** MX, SPF (TXT), DKIM, DMARC.
99. **VPN types?** Site-to-site (IPsec), client/remote access (OpenVPN, WireGuard), SSL VPN.
100. **IPsec phases?** IKE phase 1 (secure channel), phase 2 (data tunnels SAs).
101. **What is a DMZ?** A network segment for public-facing services, isolated from the internal network.
102. **Zero trust networking?** Never trust by network location. Authenticate and authorise every request.
103. **What is a WAF?** A web application firewall: L7 filtering (SQL injection, XSS, bots, rate limits).
104. **DDoS types?** Volumetric (L3/L4 floods), protocol (SYN), application (HTTP floods).
105. **Rate limiting?** Token or leaky bucket at the gateway or WAF.
106. **Service discovery?** DNS-based (Cloud Map, CoreDNS) or registry-based (Consul).
107. **Service mesh networking?** Sidecar proxies with mTLS, retries and routing.
108. **Kubernetes networking model?** Every pod has an IP and can reach every pod without NAT. Services provide virtual IPs.
109. **Overlay networks?** VXLAN/GENEVE encapsulation across hosts.
110. **QUIC?** A UDP-based transport with TLS 1.3 built in. Used by HTTP/3.

## 🟠 Advanced / Cloud networking (111–150)

111. 🔥 **VPC design basics?** Choose a non-overlapping CIDR (e.g. /16), use 3 AZs, public/private/DB subnets per AZ, NAT per AZ for HA, endpoints for AWS services.
112. **AWS reserved IPs per subnet?** 5: network, +1 VPC router, +2 DNS, +3 reserved, broadcast.
113. 🔥 **Security group vs NACL (again, deeper)?** SGs reference other SGs (identity-like), stateful, allow-only. NACLs use number-ordered rules, are stateless, have explicit deny, and need ephemeral ports opened for return traffic.
114. **IGW vs NAT GW vs egress-only IGW?** IGW: two-way internet for public IPs. NAT GW: outbound-only IPv4 for private subnets. Egress-only IGW: outbound-only IPv6.
115. **NAT GW HA?** It's AZ-scoped, so create one per AZ with matching route tables.
116. **VPC endpoints gateway vs interface?** Gateway endpoints (S3/DynamoDB) work through route tables and are free. Interface endpoints are ENIs with private DNS and are paid.
117. **Endpoint policies?** Restrict which buckets or actions are allowed through an endpoint.
118. **VPC peering vs TGW vs PrivateLink vs Cloud WAN?** Peering for a few VPCs (non-transitive). TGW as a hub for many VPCs and on-prem. PrivateLink to expose one service. Cloud WAN for global managed networks.
119. **TGW route tables and segmentation?** Separate route tables isolate prod from non-prod.
120. **Direct Connect + VPN backup?** DX is primary. VPN over the internet is the failover, chosen by BGP path preference.
121. **DX virtual interfaces?** Private VIF (to a VPC or DX gateway), public VIF (AWS public services), transit VIF (TGW).
122. **Route 53 Resolver endpoints?** Inbound (on-prem queries AWS private zones) and outbound (AWS queries on-prem DNS) with forwarding rules.
123. **Private hosted zones?** Internal DNS associated with VPCs.
124. **Route 53 failover with health checks?** Primary/secondary records that switch on health check failure.
125. **Latency vs geolocation routing?** Latency picks the lowest measured latency region. Geolocation picks by the user's location (compliance, localisation).
126. **CloudFront origins and behaviours?** Path-based origins (S3, ALB), cache policies, origin request policies, OAC.
127. **Global Accelerator?** Anycast static IPs on the AWS backbone, with fast regional failover for TCP/UDP.
128. **ALB advanced features?** Weighted target groups, OIDC/Cognito auth, fixed responses, redirects, WAF.
129. **NLB specifics?** Static or Elastic IPs, preserves the source IP, TLS termination, PrivateLink.
130. **VPC Flow Logs fields?** srcaddr, dstaddr, srcport, dstport, protocol, packets, bytes, action (ACCEPT/REJECT), log-status.
131. **Reachability Analyzer?** Analyses the path between two resources and finds the blocking component.
132. **Network Access Analyzer?** Finds unintended network access paths.
133. **Traffic Mirroring?** Copies ENI traffic to an IDS for inspection.
134. **AWS Network Firewall vs SG vs WAF?** Network Firewall: VPC-level stateful/IDS with domain filtering. SG: instance level. WAF: HTTP L7.
135. **Centralised egress design?** A TGW + inspection VPC with Network Firewall + NAT. Spoke VPCs have no IGW.
136. **IP exhaustion in EKS?** VPC CNI uses many IPs. Use prefix delegation or secondary CIDRs (100.64/10).
137. **Overlapping CIDRs with a partner?** PrivateLink, or NAT through a private NAT gateway.
138. **Private NAT Gateway?** NAT between private networks (overlapping CIDR scenarios).
139. **MTU issues across VPN/DX?** VPN MTU is lower (~1399/1436). PMTUD with ICMP blocked causes hangs. Clamp the MSS.
140. **Jumbo frames in AWS?** 9001 within the VPC. Traffic over the IGW, VPN or peering in some cases is limited to 1500.
141. **Cross-AZ data cost and design?** Keep chatty traffic in the same AZ (zonal endpoints, topology-aware routing).
142. **IPv6 in VPC?** /56 per VPC and /64 per subnet. All addresses are global. Use an egress-only IGW for private-like outbound.
143. **TLS at scale: ACM?** Free, auto-renewing public certs for ALB/CloudFront/API Gateway. Private CA for internal mTLS.
144. **Certificate pinning drawbacks?** Rotation breaks clients; prefer CT monitoring.
145. **DNSSEC?** Signs DNS records to prevent spoofing (Route 53 supports signing).
146. **Network segmentation for PCI/HIPAA?** Separate VPCs/accounts, restrictive SGs, Network Firewall, flow logs, no direct internet.
147. **Hybrid DNS flow example?** An EC2 instance resolves `corp.local` through the VPC resolver → outbound endpoint rule → on-prem DNS.
148. **Kubernetes Service vs Ingress vs Gateway networking?** Service gives an L4 virtual IP. Ingress/Gateway give L7 routing through a controller (ALB).
149. **eBPF networking (Cilium)?** Replaces iptables-based kube-proxy and gives L7 policies and observability (Hubble).
150. **Designing for 99.99% network availability?** Multi-AZ everything, redundant NAT/VPN/DX, health-checked DNS, no single points of failure.

## 🔴 Scenarios & troubleshooting (151–200)

151. 🔥 **Website is down. Network-first approach?** DNS resolves (`dig`) → TCP connect (`nc -zv host 443`) → TLS (`openssl s_client`) → HTTP (`curl -v`) → LB target health → app logs. Layer by layer, bottom up.
152. 🔥 **"Connection refused" vs "Connection timed out"?** Refused: the host is reachable but nothing listens, or a firewall actively rejects. Timed out: packets are dropped (SG, NACL, route, firewall) or the host is down.
153. **"Could not resolve host".** DNS: resolv.conf, resolver reachability, record existence, private zone association.
154. **Intermittent DNS failures.** Resolver throttling (VPC 1024 pps per ENI), UDP drops, ndots search storms. Add caching (nscd, NodeLocal DNS).
155. **DNS change not taking effect.** Old TTL cached. Wait or flush caches; check that the NS delegation is correct.
156. 🔥 **EC2 in a private subnet can't download packages.** No NAT route, the NAT is in the wrong subnet, NACL blocks ephemeral ports, SG egress is restricted, DNS hostnames are disabled.
157. **Two VPCs peered but can't talk.** Routes missing on both sides, SGs not allowing the peer CIDR, NACLs, overlapping CIDRs, DNS resolution option disabled.
158. **On-prem can't reach a VPC over VPN.** Tunnel status, BGP routes advertised and propagated, route tables, SG/NACL, on-prem firewall, overlapping ranges.
159. **Slow file transfer over VPN.** MTU fragmentation, single-tunnel throughput limits (~1.25Gbps), latency × window size. Use DX or parallel streams.
160. **Users in one country report timeouts only.** Regional ISP routing or geo-blocking WAF rules. Test from that region (synthetic checks), use CloudFront or Global Accelerator.
161. 🔥 **SSL error: certificate name mismatch.** The certificate doesn't cover the hostname (SAN). Check SNI, wildcard coverage, and the CNAME pointing to the wrong LB.
162. **SSL error: incomplete chain.** The server isn't sending the intermediates. Fix the cert bundle (ACM handles this).
163. **Certificate expired in production.** Renew and deploy, then automate with ACM or cert-manager and expiry alerts 30 days ahead.
164. **Mixed content warnings.** Page loads HTTP resources over HTTPS. Fix the URLs and add an HSTS/CSP upgrade.
165. **ALB 502 after deploy.** App crashing, wrong port, keep-alive timeout lower than the ALB's 60s idle timeout, malformed headers.
166. **ALB 504 on long requests.** Raise the idle timeout or move the work to async processing.
167. **NLB clients see the wrong source IP / can't connect.** Client IP preservation needs the SG to allow client CIDRs (not the NLB). For IP targets, check proxy protocol.
168. **CloudFront returns stale content.** Cache TTLs. Invalidate, or use versioned asset names.
169. **CloudFront 403 from S3 origin.** OAC/OAI not set up, the bucket policy missing the CloudFront principal, KMS permissions, wrong object path.
170. **API latency high for some users.** Trace by region, check CDN hit ratio, TLS handshake time (`curl -w` timings), backend time.
171. **Measure where time goes with curl.**
```bash
curl -o /dev/null -s -w 'dns:%{time_namelookup} tcp:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n' https://site
```
172. **Packet loss between services.** `mtr`, interface errors, overloaded NAT/instance bandwidth limits (check `bw_out_allowance_exceeded` ENA stats).
173. **Connection resets (RST) intermittently.** Idle timeouts at the NAT/LB (350s NAT GW idle timeout) → TCP keepalives less than the idle timeout.
174. **NAT Gateway port allocation errors.** Too many connections to one destination (55k limit per destination). Add NAT GWs or IPs, reuse connections.
175. **Kubernetes pod can't reach an external API.** NetworkPolicy egress, NAT, DNS (CoreDNS), SG for pods, proxy env vars.
176. **Pods can reach each other by IP but not by service name.** CoreDNS issue or wrong namespace FQDN.
177. **Service works on the node, not from another node.** SG between nodes, CNI issues, kube-proxy rules.
178. **Need to capture traffic to debug.** `tcpdump -i any host 10.0.1.5 and port 443 -w cap.pcap`, analysed in Wireshark.
179. **Find which process holds port 443.** `ss -lntp 'sport = :443'`.
180. **Can ping but can't curl.** ICMP is allowed but TCP 443 is blocked, or the service is down or bound to localhost.
181. **Can curl by IP but not by hostname.** DNS issue, or the virtual host/SNI requires the hostname: `curl --resolve host:443:IP https://host`.
182. **Traffic works for HTTP but HTTPS hangs.** MTU/PMTUD (large TLS certificate packets dropped) or the firewall blocks 443.
183. **Large file downloads stall at the same point.** MTU black hole. Clamp the MSS, allow ICMP fragmentation-needed.
184. **High latency between AZs?** Usually < 2ms. Higher values point to an instance network limit or a noisy app; check the ENA stats.
185. **Design a network for a 3-tier app.** VPC /16, 3 AZs × (public /24, app /22, db /24), ALB in public, NAT per AZ, SG chain ALB→app→db, endpoints for S3/ECR/logs, flow logs.
186. **Design hybrid connectivity for a bank.** Redundant DX at two locations + VPN backup, TGW, Resolver endpoints, Network Firewall inspection, no internet egress from workloads.
187. **Expose an internal service to a partner securely.** PrivateLink (NLB + endpoint service) with allowed principals, or API Gateway with mTLS/WAF.
188. **Plan CIDRs for 50 VPCs across regions.** IPAM, a non-overlapping /16 per VPC from a /8, region blocks, room for growth.
189. **Block a malicious IP quickly.** WAF IP set (L7) or a NACL deny (L3). SGs can't deny.
190. **Allow only the company IP to the admin panel.** ALB listener rule on source IP, or a WAF IP set, or an SG on a separate internal ALB.
191. **Reduce latency for global users.** CloudFront, multi-region with latency routing, Global Accelerator, HTTP/2/3, keep-alive, compression.
192. **Migrate DNS to Route 53 without downtime.** Copy the records, lower TTLs at the old provider, switch the NS at the registrar, monitor, keep the old zone until the TTLs expire.
193. **Blue/green via DNS issues?** Client caching beyond the TTL. Prefer LB-level weighted switching.
194. **Sudden spike in data-transfer cost.** Check flow logs and CUR: cross-AZ chatter, NAT processing, internet egress, a misconfigured replication.
195. **Detect port scanning / unusual traffic.** GuardDuty, flow logs analysed in Athena, alarms on REJECT spikes.
196. **App sees all requests from the LB IP.** Read `X-Forwarded-For` (ALB) or enable proxy protocol (NLB).
197. **Websocket connections drop every 60s.** The LB idle timeout. Raise it or send pings.
198. **gRPC through ALB not working.** Enable the HTTP/2 + gRPC protocol version on the target group, and use TLS.
199. **Explain DNS/TLS to a non-technical person.** DNS is the phone book; TLS is a sealed envelope with a verified ID.
200. 🔥 **Tell me about a network issue you solved.** STAR, e.g. "Intermittent resets from a NAT idle timeout of 350s on long DB connections; enabled TCP keepalive at 60s; errors went to zero."

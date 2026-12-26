<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/dos-attack/main/content/dos-attack.svg"></p>

A Denial-of-Service (DoS) attack is a cybersecurity threat in which an attacker aims to make a system, server, application, or network unavailable to legitimate users. This is accomplished by exhausting its resources or causing service disruptions.

The main objective of a DoS attack is to compromise availability by depleting resources such as CPU, memory, bandwidth, or connection tables. Unlike a Distributed Denial-of-Service (DDoS) attack, which involves multiple systems (like a botnet) generating attack traffic, a DoS attack typically originates from a single source.

## How a DoS Attack Works
1. Target Identification: The attacker identifies a server, application, protocol endpoint, or network service to disrupt.
2. Attack Initiation: The attacker sends a high volume of requests, low-rate traffic that holds resources open, or malformed/resource-heavy requests that exploit weaknesses in processing or protocols.
3. Resource Exhaustion: The target depletes CPU cycles, memory, bandwidth, or concurrent connection slots while handling or trying to process the incoming load.
4. Service Disruption: As a result, the system becomes slow, unresponsive, or completely unavailable to legitimate users.
5. Continued Disruption: The attacker persists with the requests, open connections, or triggers repeated actions to keep the service degraded or offline.

## DoS Attack Impact
- Service Unavailability: Legitimate users cannot access websites, applications, APIs, or network services.
- Performance Degradation: Users experience high latency, dropped packets, and slow response times.
- Resource Exhaustion: CPU, memory, bandwidth, or connection limits reach saturation.
- Business Disruption: Day-to-day operations, transactions, and customer support services are stalled.
- Financial Loss: Outages can lead to lost revenue, costs related to incident response and recovery, and potential penalties for failing to meet Service Level Agreements (SLAs).
- Reputational Damage: Frequent downtime damages customer trust and undermines brand credibility.
- Infrastructure Disruption: Related internal services and applications may fail or experience cascading issues.

## DoS Attack Mitigating
- Traffic Filtering: Filter out unwanted, spoofed, malformed, or anomalous traffic based on source patterns, protocol characteristics, and behavioral indicators before it reaches critical systems.
- Rate Limiting: Implement rate limits for clients, IP addresses, sessions, or tokens at both the network and application layers to control excessive requests or connections.
- Web Application Firewalls (WAF): Inspect HTTP/HTTPS traffic to identify and block abusive request floods, malicious bots, and application-layer attacks.
5.  Load Balancing: Distribute legitimate traffic across multiple healthy servers or availability zones to prevent any single server from becoming overwhelmed.
- Resource Monitoring and Alerting: Continuously monitor CPU usage, memory, bandwidth, packet rates, and connection counts to detect unusual activity and trigger automated responses.
- Intrusion Detection and Prevention Systems (IDS/IPS): Identify suspicious traffic patterns and behaviors, blocking known attack signatures or anomalous traffic.
- Connection Management: Enforce connection timeouts, backlog limits, and per-client connection caps to prevent idle, excessive, or half-open connections from consuming system resources.
- Incident Response Planning: Establish clear procedures for attack detection, traffic filtering, mitigation, escalation, service restoration, and post-incident recovery.
- Regular Security Testing: Conduct controlled security exercises and resilience testing to evaluate system capacity, failover mechanisms, traffic filtering, mitigation procedures, and recovery capabilities.

## Example

Clone this current repo recursively
```sh
git clone --recurse-submodules https://github.com/qeeqbox/dos-attack
```
Run the webapp using Python
```sh
python3 dos-attack/vulnerable-web-app/webapp.py
```
Change the max-clients value in the config.xml to 2
<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/dos-attack/main/content/1.png"></p>
Open the webapp stats page in your browser 127.0.0.1:5142/stats
<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/dos-attack/main/content/2.png"></p>
Modify the script so that one PC sends 5 requests sequentially, waiting 2 seconds between each request
<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/dos-attack/main/content/3.png"></p>
Rut it, all five clients sent the requests simultaneously, but only two successfully received them

```sh
PC 1 | Client 3 | Status 200 | 1.01s
PC 1 | Client 1 | Status 200 | 1.01s
PC 1 | Client 2 | Failed
PC 1 | Client 5 | Failed
PC 1 | Client 4 | Failed
```

The app may also show broken pip errors
```sh
[127.0.0.1] [25/Dec/2026 15:10:35] "GET /stats HTTP/1.1" 200 -
Error: [Errno 32] Broken pipe
[127.0.0.1] [25/Dec/2026 15:10:36] "GET /stats HTTP/1.1" 200 -
```

## Code
When a user interacts with the app, a semaphore limits the number of threads or processes that can access a shared resource simultaneously.

```py
def handle(self):
    try:
        with SEMAPHORE_LOCK:
            super().handle()
    except Exception as error:
        self.close_connection = True
        print(f"Error: {error}", flush=True)
```

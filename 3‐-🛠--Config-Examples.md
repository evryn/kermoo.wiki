At this page, you'll find some ready-to-use config examples that we prepared for a few use cases.

## Initial Startup Delay Testing
Simulate a scenario where your application has a delayed startup, e.g., because of some initialization or database connectivity delays. It helps in assessing the application's resilience during slow startups and how the surrounding infrastructure, like orchestration platforms or load balances, responds to these delays.

The example below adds a delay for the application startup. The delay is between 5 to 10 seconds (chosen randomly). 

```yaml
process:
  delay: 5s to 10s
```

## Random Process Termination
Randomly terminate the application process to simulate unexpected failures. It evaluates the application's and infrastructure's recovery mechanisms. Helps in ensuring data integrity and consistency during sudden shutdowns.

The example below terminates the application somewhere between 4 to 10 seconds (chosen randomly) and the exit code is `20`.

```yaml
process:
  exit:
    after: 4s to 10s
    code: 20
```

## Web Server Fault Simulation
 Introduce random failures in your web server to understand how the application behaves during intermittent connectivity. It's critical for assessing how gracefully your application fails over, retries, and how it manages sessions during brief outages.

With the example below, a web server will be initiated and start listening on `0.0.0.0:80`. By default, it will have three routes available: `/`, `/livez`, `/readyz`, `/healthz`. There is a %70 failure chance which gets computed every second. When it fails, the web server will stop listening and when it succeed, it starts listening again.

```yaml
webServers:
- interface: 0.0.0.0
  port: 80
  fault:
    percentage: 70
    interval: 1s
```

## Route-Specific Failures
Simulate failures on specific API routes, causing them to randomly fail or delay responses. Understand the application's resilience against failures in external dependencies represented by those routes, and how the clients consuming these APIs handle failures. You can also test your health probes and failover mechanism.

The example below defines a web server listening on all network interfaces (0.0.0.0) at port 80. It serves a single route, `/livez`, which responds with a "whoami" style of content, including detailed server-specific information. Additionally, this route has been configured to exhibit failure behavior: it will fail to respond accurately to incoming requests with a variable percentage chance between 40% to 60% for each second. When the route does respond, it introduces a delay of 1 second in sending the response back to the requester.

```yaml
webServers:
- interface: 0.0.0.0
  port: 80
  routes:
  - path: /livez
    content:
      whoami: true
      serverInfo: true
    failure:
      percentage: 40 to 60
      interval: 1s
      responseDelay: 1s
```

## Livez and Readyz Probes
`livez` probes check if an application is running and might restart it if not. `readyz` probes, however, ascertain that a live application can also handle traffic. Using `livez` ensures the app is operational, while `readyz` confirms its readiness to serve traffic. This distinction improves traffic routing, decreases downtime, and enhances user experience by preventing requests to unprepared instances.

The configuration below sets up a web server on port 80 with two routes: `/livez` and `/readyz`. Both routes display server identity and request details. The `/livez` route may fail based on a 30% chance every 2 seconds, following the `disaster` plan. The `/readyz` route requires both `disaster` and `unready` plans to be non-failing to respond properly. In essence, `/readyz` acts as a stricter health check, demanding that both conditions (30% failure every 2 seconds and 40% failure every 3 seconds) are satisfied to be considered "ready".

```yaml
webServers:
- interface: 0.0.0.0
  port: 80
  routes:
  - path: /livez
    content:
      whoami: true
      serverInfo: true
    failure:
      planRefs:
      - disaster
  - path: /readyz
    content:
      whoami: true
      serverInfo: true
    failure:
      planRefs:
      - disaster
      - unready

plans:
- name: disaster
  percentage: 30
  interval: 2s
- name: unready
  percentage: 40
  interval: 3s
```

## Simulated Memory Leak
It continuously increase the application's memory usage, simulating a memory leak scenario. It evaluates how the system reacts to an application that's gradually consuming more memory, testing both the application's and infrastructure's monitoring and alerting capabilities.


The configuration below represents a memory leak scenario. Starting with a leak of 10Mi, the system will progressively increase the leak size every 2 seconds, moving through the specified values: 30Mi, 100Mi, 200Mi, and finally 1G. After reaching the last value, the pattern will repeat from the first value, causing a continuous, repetitive, and exponential growth in memory consumption. Without a specified duration, this memory leak pattern will persist indefinitely, simulating a severe resource drainage scenario.

```yaml
memoryLeak:
  size: 10Mi, 30Mi, 100Mi, 200Mi, 1G
  interval: 2s
```

## Simulated CPU Spike
Intermittently consume high CPU, simulating scenarios where the application experiences sudden traffic spikes or processes heavy tasks. It helps in assessing how your cluster handles resource contention, ensuring that it doesn't starve other processes and can recover once the load reduces or perform proper restrictions.

The configuration below dictates a CPU load test. Every 2 seconds, the system selects a CPU load percentage randomly between 70% and 90% - for all cores. As there's no specified duration, this random load fluctuation will continue indefinitely, consistently stressing the CPU within the given range.

```yaml
cpuLoad:
  percentage: 70 to 90
  interval: 2s
```

## Complex Multi-Module Failures
Combine multiple modules like memory leaks, CPU spikes, and web server faults to simulate a multi-failure scenario. This is a stress test that determines the application's robustness when multiple components fail simultaneously. It's a worst-case scenario test that ensures if the system can handle such rare occurrences, it can handle lesser failures comfortably.

The configuration below sets up a process delay between 2 to 5 seconds and will trigger a process exit between 1 to 5 minutes with an exit code of 20. It establishes a web server listening on port 80 with paths `/livez` and `/readyz`, each having specific content and failure scenarios based on plans named `disaster` and `unready`. Memory leaks and CPU load tests are also linked to the `disaster` plan. The defined plans, `disaster` and `unready`, determine the rate and nature of failures, affecting memory usage, CPU load, and web server responses.


```yaml
process:
  delay: 2s to 5s
  exit:
    after: 1m to 5m
    code: 20

webServers:
- interface: 0.0.0.0
  port: 80
  routes:
  - path: /livez
    content:
      whoami: true
      serverInfo: true
    failure:
      planRefs:
      - disaster
  - path: /readyz
    content:
      whoami: true
      serverInfo: true
    failure:
      planRefs:
      - disaster
      - unready

memoryLeak:
  planRefs:
  - disaster

cpuLoad:
  planRefs:
  - disaster

plans:
- name: disaster
  percentage: 30 to 60
  size: 100Mi to 1Gi
  interval: 2s
- name: unready
  percentage: 40
  interval: 3s
```

<picture>
  <img src="./assets/profile.svg" width="920" alt="Jayasimha Reddy K · Full-stack and systems developer · Bengaluru, India" />
</picture>

[LinkedIn](https://linkedin.com/in/jayasimhareddyk) · [Email](mailto:jayasimhareddy.contact@gmail.com) · [GitHub activity](https://github.com/JAYASIMHAREDDYK#js-contribution-activity)

I’m a computer science undergrad in Bengaluru. I like following a feature all the way down, from what a user sees in a Three.js dashboard to what happens when a database goes offline or a C++ server has to resize its hash table.

## Projects

| Project | What I built | A result from testing |
| :--- | :--- | :--- |
| [STRATOS](https://github.com/JAYASIMHAREDDYK/STRATOS) | Spacecraft fault-recovery simulator with live 3D telemetry | **87.9%** fault recovery across 1,500 test episodes |
| [Sluice](https://github.com/JAYASIMHAREDDYK/Sluice) | Event-driven transaction gateway with Kafka and PostgreSQL | **2,565 req/s**, 21.9 ms p50, zero errors across 102,617 requests |
| [RedisClone](https://github.com/JAYASIMHAREDDYK/RedisClone) | C++17 in-memory datastore with asynchronous replication | **766k SET / 970k GET ops/s** on a 1M-key random workload |
| [OrderMatchingEngine](https://github.com/JAYASIMHAREDDYK/OrderMatchingEngine) | C++ limit order book with price-time priority | Nanosecond-scale matching |

<details>
<summary><b>STRATOS</b> · spacecraft fault recovery</summary>

I built a React and Three.js dashboard to watch attitude, thermal, power, and compute states change as radiation faults hit the simulated spacecraft. FastAPI and WebSockets connect it to a POMDP simulation and a PyTorch recovery agent.

Fine-tuning Qwen3-1.7B with LoRA and GRPO raised recovery from 79.4% with LSTM-PPO to 87.9% and cut catastrophic failures from 12.4% to 5.9% across three seeds. I co-authored the paper submitted to IEEE AISIGH-SD 2026.

</details>

<details>
<summary><b>Sluice</b> · getting retries right</summary>

I used Node.js and Fastify for ingestion, Redis Lua for atomic rate limiting, and SHA-256 idempotency locks to keep 10,000 concurrent duplicate requests down to one Kafka message and one PostgreSQL row. The ledger worker processes 625 transactions per second, with sorted row locks, Kafka offsets committed after the database transaction, and a dead-letter queue for retries.

In a k6 test, I took PostgreSQL offline for 30 seconds under load. Kafka buffered the backlog and the gateway lost zero requests.

</details>

<details>
<summary><b>RedisClone</b> · from epoll to replication</summary>

I built a single-threaded, edge-triggered Linux epoll reactor for RESP2, with pipelined reads and writes, incremental rehashing, and a replication backlog that supports both full snapshots and partial resync. Incremental rehashing kept resize jitter below 1.2 ms.

On identical 1M-request benchmarks, it reached 83.4% of Redis 7.0’s SET throughput and 80.1% of its GET throughput. On a single hot key, it reached 2.49M SET and 2.80M GET ops/s. Killing the primary caused zero write loss on the LAN and 59–62% loss with a simulated 10 ms WAN delay. Using `WAIT 1` brought that test to zero lost writes out of 10,000.

I ran over 1.25M libFuzzer executions with ASan and UBSan, fixed four edge cases, and committed the seed corpus.

</details>

<details>
<summary><b>OrderMatchingEngine</b> · price-time priority</summary>

Orders at the same price match in arrival order. I used contiguous, cache-conscious storage to reduce cache misses and heap allocations during placement, cancellation, and execution.

</details>

## IISc Bengaluru

**Software Engineering and Research Intern · Computational Intelligence (CINT) Lab · Jul 2025 – Sep 2026**

- I was the sole full-stack developer on the lab portal. I built it with React, Express, and MongoDB, deployed it to EC2 with CI/CD, and used JWT and role-based access for researcher and admin workflows. The portal reached 75 registered researchers and 50 monthly active users.
- I split YogaBud’s Node.js monolith into services for retrieval and ONNX inference, with Server-Sent Events for streaming replies. The production app reached about 150 registered users and 55–70 monthly active users.
- I used Whisper and ONNX Runtime on lab GPUs to transcribe and index 135 lecture videos. BM25 retrieval took 3 ms, with automated fallback to Groq and Anthropic Claude APIs.
- I enforced booking uniqueness in MongoDB with a compound index, preventing double-bookings at the database level.

## Tools I build with

<p>
  <img src="https://skillicons.dev/icons?i=react,nextjs,ts,js,threejs,tailwind,nodejs,express,fastapi,python,cpp,postgres,mongodb,redis,kafka,docker,aws,linux,git,githubactions&amp;perline=10" width="480" alt="React, Next.js, TypeScript, JavaScript, Three.js, Tailwind CSS, Node.js, Express, FastAPI, Python, C++, PostgreSQL, MongoDB, Redis, Kafka, Docker, AWS, Linux, Git, and GitHub Actions" />
</p>

| Area | Tools and techniques |
| :--- | :--- |
| Web and APIs | React 18, Next.js, TypeScript, JavaScript, Three.js, Tailwind CSS, HTML/CSS, Node.js, Fastify, Express, FastAPI, WebSockets, SSE, JWT, RBAC |
| Systems and data | C++17/20, Python, Linux epoll, POSIX sockets, Bash, PostgreSQL, MongoDB, Redis, Kafka, SQL |
| Deployment and testing | AWS EC2, Docker, GitHub Actions, Git, CMake, k6, libFuzzer, ASan, UBSan, Postman |

## Education and awards

- **MVJ College of Engineering, Bengaluru** · B.E. in Computer Science, class of 2027 · 8.0/10 CGPA
- **2nd prize, CODEX 2026** · Solar irradiance forecasting, Don Bosco College, Bengaluru
- **Top 100 of 30,000+ participants** · Meta PyTorch OpenEnv Hackathon, Scaler School

# Hi, I'm Jayasimha Reddy K

[Portfolio](https://jayasimhareddy.vercel.app/) · [LinkedIn](https://linkedin.com/in/jayasimhareddyk) · [Email](mailto:jayasimhareddy.contact@gmail.com)

I build backend services and systems software, with a focus on event-driven pipelines, HTTP gateways, and storage engines.

<img align="right" width="300" src="assets/project-stack.gif" alt="ASCII animation of the Sluice transaction pipeline, CloudShield HTTP gateway, and RedisClone datastore" />

### About me

- Computer science student at MVJ College of Engineering, class of 2027.
- Former intern at IISc Bengaluru’s CINT Lab, where I built the research portal and worked on retrieval and audio inference for YogaBud.
- I write about [my IISc research experience](https://jayasimhareddy.vercel.app/blog/my-iisc-research-experience) and [building an audio language model](https://jayasimhareddy.vercel.app/blog/building-an-audio-language-model).

### Languages and tools

- **Languages** · JavaScript, TypeScript, C++17, Python
- **Backend and storage** · Node.js, Fastify, Express, PostgreSQL, Redis, Kafka
- **Tooling and ML** · Docker, Terraform, Whisper, ONNX Runtime

### GitHub activity

[Contribution history](https://github.com/JAYASIMHAREDDYK?tab=overview) · [All public repositories](https://github.com/JAYASIMHAREDDYK?tab=repositories)

## Projects

| Featured project | What it does |
| --- | --- |
| **[Sluice](https://github.com/JAYASIMHAREDDYK/Sluice)** | Ingests transactions with Fastify, handles rate limits and retries with Redis, and queues writes through Kafka. Its worker commits ledger entries and balance updates together in PostgreSQL. |
| **[CloudShield](https://github.com/JAYASIMHAREDDYK/CloudShield)** | Inspects HTTP traffic with firewall rules and Redis-backed limits before forwarding requests to a private app. A React dashboard lets operators review decisions and manage policies. |
| **[RedisClone](https://github.com/JAYASIMHAREDDYK/RedisClone)** | Implements a RESP2 datastore in C++17 with Linux epoll, incremental rehashing, append-only persistence, and asynchronous replication. |

<details>
<summary>Sluice · Unit test run</summary>

![ASCII terminal excerpt showing nine Sluice unit tests passing](assets/sluice-tests.gif)

[Full test transcript](assets/sluice-run.txt)

</details>

<details>
<summary>CloudShield · HTTP request flow</summary>

![ASCII walkthrough showing a store request forwarded and a request matching a demo rule blocked and recorded](assets/cloudshield-flow.gif)

[Operator walkthrough](https://github.com/JAYASIMHAREDDYK/CloudShield#operator-walkthrough)

</details>

<details>
<summary>RedisClone · RESP2 session</summary>

![ASCII terminal session showing RedisClone replies to PING, SET, GET, EXPIRE, and TTL](assets/redisclone-session.gif)

[Full RESP2 transcript](assets/redisclone-run.txt)

</details>

### More projects

- [Order Matching Engine](https://github.com/JAYASIMHAREDDYK/Order-matching-engine) — C++17 limit order book with price–time priority, constant-time cancellation, and PMR allocation on the matching path.
- [PolyCache](https://github.com/JAYASIMHAREDDYK/PolyCache) — Fixed-capacity C++17 cache with interchangeable LRU, LFU, and FIFO eviction policies.
- [Audio Language Model](https://github.com/JAYASIMHAREDDYK/Audio-Language-Model-SHIH26-TID-320) — Speech transcription and audio interaction pipeline.
- [Seconds Ahead](https://github.com/JAYASIMHAREDDYK/Second-Ahead) — ESP32-based collision-warning prototype with ultrasonic sensors and a browser telemetry dashboard.
- [Troopod](https://github.com/JAYASIMHAREDDYK/Troopod) — Shopify theme for a home-care store, with configurable sections and an Ajax cart.
- [STRATOS](https://jayasimhareddy.vercel.app/blog/how-i-built-stratos) — Spacecraft fault-recovery simulator. I built its 3D telemetry dashboard.

# Jayasimha Reddy K

I build backend services and systems software in Node.js, C++, and Python. I study computer science at MVJ College of Engineering (class of 2027) and previously interned at the Indian Institute of Science (IISc), Bengaluru.

[Portfolio](https://jayasimhareddy.vercel.app/) · [LinkedIn](https://linkedin.com/in/jayasimhareddyk) · [Email](mailto:jayasimhareddy.contact@gmail.com)

## Featured projects

### [Sluice](https://github.com/JAYASIMHAREDDYK/Sluice)

An event-driven transaction ingestion gateway built with Node.js and Fastify. Redis handles rate limits and idempotency checks, Kafka buffers accepted requests, and a worker writes ledger entries and balance updates in the same PostgreSQL transaction.

<details>
<summary>View the unit test run</summary>

![ASCII terminal excerpt showing nine Sluice unit tests passing](assets/sluice-tests.gif)

[Full test transcript](assets/sluice-run.txt)

</details>

### [CloudShield](https://github.com/JAYASIMHAREDDYK/CloudShield)

An HTTP security gateway built with Express, Redis, and PostgreSQL. It checks web application firewall rules and shared rate limits before forwarding traffic to a private upstream service. A React dashboard lets operators review gateway decisions and manage policies.

<details>
<summary>View the request flow</summary>

![ASCII walkthrough showing a store request forwarded and a request matching a demo rule blocked and recorded](assets/cloudshield-flow.gif)

[Operator walkthrough](https://github.com/JAYASIMHAREDDYK/CloudShield#operator-walkthrough)

</details>

### [RedisClone](https://github.com/JAYASIMHAREDDYK/RedisClone)

An in-memory datastore written in C++17 that speaks RESP2. It uses an epoll event loop on Linux and implements incremental rehashing, append-only persistence, and asynchronous primary–replica replication.

<details>
<summary>View a RESP2 session</summary>

![ASCII terminal session showing RedisClone replies to PING, SET, GET, EXPIRE, and TTL](assets/redisclone-session.gif)

[Full RESP2 transcript](assets/redisclone-run.txt)

</details>

## Other projects

- [Order Matching Engine](https://github.com/JAYASIMHAREDDYK/Order-matching-engine) — C++17 limit order book with price–time priority, constant-time cancellation, and PMR allocation on the matching path.
- [PolyCache](https://github.com/JAYASIMHAREDDYK/PolyCache) — Fixed-capacity C++17 cache with interchangeable LRU, LFU, and FIFO eviction policies.
- [Audio Language Model](https://github.com/JAYASIMHAREDDYK/Audio-Language-Model-SHIH26-TID-320) — Speech transcription and audio interaction pipeline.
- [Seconds Ahead](https://github.com/JAYASIMHAREDDYK/Second-Ahead) — ESP32-based collision-warning prototype with ultrasonic sensors and a browser telemetry dashboard.
- [Troopod](https://github.com/JAYASIMHAREDDYK/Troopod) — Shopify theme for a home-care store, with configurable sections and an Ajax cart.
- [STRATOS](https://jayasimhareddy.vercel.app/blog/how-i-built-stratos) — Spacecraft fault-recovery simulator. I built its 3D telemetry dashboard.

## Research and writing

At the IISc CINT Lab, I built the lab’s research portal and worked on Python retrieval and audio inference for YogaBud using BM25, Whisper, and ONNX Runtime.

[IISc research experience](https://jayasimhareddy.vercel.app/blog/my-iisc-research-experience) · [Building an audio language model](https://jayasimhareddy.vercel.app/blog/building-an-audio-language-model)

<p align="center">
  <img src="assets/profile-cover.webp" width="960" alt="Jayasimha Reddy K, Bengaluru, India. Node.js, Python, and C++." />
</p>

<p align="center">
  <a href="https://jayasimhareddy.vercel.app/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/jayasimhareddyk">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:jayasimhareddy.contact@gmail.com">Email</a>
</p>

I build backend services in **Node.js** and retrieval and inference systems in **Python**. I’m a computer science student at MVJ College of Engineering (class of 2027) and a former software engineering and research intern at IISc Bengaluru.

## Sluice · Transaction ingestion in Node.js

A gateway for accepting transactions and recording them in a ledger. Fastify takes the request, Redis checks the request key and rate limit, and Kafka queues the transaction. The worker writes the ledger entry and balance update together in PostgreSQL.

[![Sluice operations console showing recent transactions, queue backlog, and service health](assets/sluice-console.jpg)](https://github.com/JAYASIMHAREDDYK/Sluice)

<sub>Operations console with sample data.</sub>

[Source and architecture](https://github.com/JAYASIMHAREDDYK/Sluice) · [Load test and conditions](https://github.com/JAYASIMHAREDDYK/Sluice#historical-benchmark)

<details>
<summary>Watch the local unit tests · 9 passed</summary>

![Sluice unit test output showing nine passing tests](assets/sluice-tests.gif)

[Read the transcript](assets/sluice-run.txt)

</details>

## Research and applied AI · Python

**IISc Bengaluru, CINT Lab** · Jul 2025 – Sep 2026

I built the lab’s research portal and worked on YogaBud’s Python retrieval and inference services. The audio pipeline used Whisper and ONNX Runtime, while BM25 searched a collection of 135 transcripts. The research write-up reports **3.1 ms mean retrieval time** in its benchmark.

[Inside IISc CINT Lab](https://jayasimhareddy.vercel.app/blog/my-iisc-research-experience) · [Audio pipeline](https://jayasimhareddy.vercel.app/blog/building-an-audio-language-model)

I also built the 3D telemetry dashboard for **STRATOS**, a spacecraft fault-recovery simulator. [STRATOS write-up](https://jayasimhareddy.vercel.app/blog/how-i-built-stratos)

## Systems projects · C++

- **[RedisClone](https://github.com/JAYASIMHAREDDYK/RedisClone)** · A C++17 datastore that speaks RESP2, with a Linux epoll event loop, incremental rehashing, and asynchronous replication.
- **[Order Matching Engine](https://github.com/JAYASIMHAREDDYK/Order-matching-engine)** · A limit order book that matches by price and then arrival time, with PMR allocation on the execution path.

<details>
<summary>Watch a local RedisClone session</summary>

![Local RedisClone server replying to PING, SET, GET, EXPIRE, and TTL](assets/redisclone-session.gif)

[Read the RESP2 transcript](assets/redisclone-run.txt)

</details>

---

**Awards** · Second prize at CODEX 2026 for solar irradiance forecasting · Top 100 at Meta PyTorch OpenEnv

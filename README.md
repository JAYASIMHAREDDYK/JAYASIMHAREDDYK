# Jayasimha Reddy K

**Node.js backend engineering · Python retrieval and inference · C++ systems**

Computer Science ’27 at MVJ College of Engineering. Bengaluru. Former software engineering and research intern at IISc’s CINT Lab.

[Portfolio](https://jayasimhareddyk.vercel.app/) · [LinkedIn](https://linkedin.com/in/jayasimhareddyk) · [Email](mailto:jayasimhareddy.contact@gmail.com)

## Sluice · What happens when a request is retried?

![Excerpt from a local Sluice unit test run with nine passing tests](assets/sluice-tests.gif)

Fastify accepts the request, Redis checks its idempotency key, and Kafka holds it until the worker can write to PostgreSQL. The database deduplication key also protects the balance update when a Kafka record is replayed. [Source](https://github.com/JAYASIMHAREDDYK/Sluice) · [Test output](assets/sluice-run.txt)

<details>
<summary>See the operations console</summary>

![Sluice operations console populated with sample data](assets/sluice-console.jpg)

</details>

## IISc · From spoken audio to a streamed response

At the CINT Lab, I worked on the research portal and YogaBud. The audio pipeline used Whisper and ONNX Runtime, and the retrieval service searched an in-memory BM25 index over 135 transcripts. The IISc write-up reports **3.1 ms mean retrieval time** in its comparison. [IISc engineering write-up](https://jayasimhareddyk.vercel.app/blog/my-iisc-research-experience) · [Audio pipeline write-up](https://jayasimhareddyk.vercel.app/blog/building-an-audio-language-model)

I also built the 3D telemetry dashboard for **STRATOS**, a spacecraft fault-recovery simulation. [STRATOS write-up](https://jayasimhareddyk.vercel.app/blog/how-i-built-stratos)

## C++ · At the wire and in the order book

![A live local RedisClone session showing RESP2 replies to PING, SET, GET, EXPIRE, and TTL](assets/redisclone-session.gif)

**RedisClone** is a C++17 datastore with a Linux epoll event loop and asynchronous replication. The clip shows real RESP2 replies from a locally built server. [Source](https://github.com/JAYASIMHAREDDYK/RedisClone) · [Transcript](assets/redisclone-run.txt)

**Order Matching Engine** is a limit order book with price-time priority. Orders at the same price execute in arrival order. [Source](https://github.com/JAYASIMHAREDDYK/Order-matching-engine)

**Selected awards:** CODEX 2026 second prize and Meta PyTorch OpenEnv Hackathon Top 100.

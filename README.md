# Interview Prep — DSA, System Design, Databases, AI Engineering, Elasticsearch, RabbitMQ, Redis & OS/Networking

Eight interactive, self-study courses for software-engineering interview and skills
prep, hosted as static HTML on GitHub Pages.

**Live site:** https://tolamson.github.io/interview-prep/

## Courses

- **[Data Structures & Algorithms](dsa/index.html)** — 42 lessons covering the ~20
  coding-interview patterns (two pointers, sliding window, binary search, trees, graphs,
  dynamic programming, and more). Each lesson runs the brute force → insight → invariant
  chain with schematic play-through diagrams, a fully worked LeetCode problem per technique,
  a graded practice ladder, and a self-test. See the [DSA roadmap](dsa/dsa-roadmap.html).
- **[System Design](system-design/lessons/index.html)** — 43 lessons from back-of-envelope
  estimation through real designs (rate limiter, message queues, consistent hashing, news
  feed, payment system, order-matching engine). See the
  [System Design roadmap](system-design/system-design-roadmap-v2.html).
- **[Databases & SQL](database/index.html)** — relational databases taught through PostgreSQL,
  for interviews and real engineering. A 55-lesson map across ten phases: the relational model
  and schema design, SQL from joins and aggregation through CTEs and window functions, indexing
  and the query planner (EXPLAIN), transactions, isolation and MVCC, Postgres power features
  (JSONB, full-text search, partitioning), single-node operations, a full phase on **distributed
  PostgreSQL** (replication, read-after-write under lag, failover and split-brain,
  change-data-capture, the dual-write/outbox problem, and sharding), and an applied
  design-and-interview capstone. The first lesson — why a database, the relational model, and
  ACID — is live and interactive; the rest are mapped. See the
  [Databases course map](database/index.html).
- **[AI Engineering](ai-engineering/index.html)** — building applications on foundation
  models, the AI layer on top of strong software engineering. A 48-lesson map across nine
  phases (model internals, prompting, evaluation, RAG, agents, fine-tuning, inference, ops,
  safety); all forty-eight lessons are live and interactive — the AI-engineering landscape,
  how a foundation model works, tokenization & token economics, sampling & decoding,
  embeddings & the vector space, the model landscape & choosing a model, prompting as a
  discipline, structured output & function calling, prompts as assets, defensive prompting,
  why evaluation is the core problem, the three kinds of eval, golden sets & eval-driven
  development, evaluating the whole system, CI gates & catching regressions, the RAG pipeline,
  embeddings & vector databases, chunking strategies, hybrid search & re-ranking, context
  engineering, GraphRAG & agentic retrieval, evaluating retrieval quality, the augmented
  LLM, workflows vs agents, tool use & function calling, the Model Context Protocol,
  orchestration patterns, agent memory, human-in-the-loop & the harness, agent & trajectory
  evaluation, shipping an agent MVP, when to fine-tune (and when not to), SFT, RLHF & DPO,
  parameter-efficient fine-tuning (LoRA & QLoRA), dataset engineering, latency & throughput
  metrics, model optimization (quantization, distillation, pruning), service optimization
  (KV cache, batching, speculative decoding), model routing & cost engineering, the AI
  engineering stack, model gateways & deployment, observability for AI, the feedback loop,
  prompt injection & jailbreaks, guardrails & content safety, MCP security & least-privilege
  tools, hallucination & faithfulness, and responsible AI & human oversight.
- **[Elasticsearch](elasticsearch/index.html)** — the search & analytics engine and the
  Elastic Stack. A 45-lesson map across ten phases: engine internals (the inverted index,
  text analysis, the write path), data modeling & mapping, querying & relevance (BM25 and
  ES|QL), aggregations, sharding & scale, the modern vector / semantic / hybrid-search AI
  layer (kNN, BBQ, ELSER, `semantic_text`, retrievers & RRF, RAG), the ELK pipeline,
  production operations, and an interview & system-design capstone. The first five lessons —
  why Elasticsearch exists, the cluster → index → shard → segment mental model, documents,
  indices & data streams, talking to the cluster (REST, `_cat` & Bulk), and the inverted index —
  are live and interactive (5 of 45); the rest are mapped.
- **[RabbitMQ](rabbitmq/index.html)** — the message broker, for backend and system-design
  interviews. A 45-lesson map across ten phases: why messaging and the broker model, the AMQP
  entity model (exchange → binding → queue), exchanges & routing, queues & messages (classic /
  quorum / streams), reliability & delivery guarantees (acks, publisher confirms, dead-lettering,
  idempotency), consumers & throughput, clustering & high availability (quorum queues, Raft,
  Khepri), streams & multi-protocol (native AMQP 1.0, MQTT), production operations, and a
  patterns & interview capstone. The first lesson — why RabbitMQ exists — is live and
  interactive; the rest are mapped.
- **[Redis](redis/index.html)** — the in-memory data-structure store, for interviews and real
  engineering. A 45-lesson map across ten phases: why in-memory and the single-threaded model,
  the core and advanced data types, caching patterns & eviction, persistence (RDB/AOF),
  programmability (transactions, Lua, distributed locks, rate limiting), replication & Redis
  Cluster, the modern Redis 8 platform (Search, JSON, vector search for AI/RAG, semantic
  caching), production operations, and a patterns & interview capstone. The first six lessons —
  why Redis exists, the data-structure server mental model, the single-threaded event loop,
  talking to Redis (`redis-cli`, RESP & the command model), strings & the keyspace, and hashes —
  are live and interactive (6 of 45); the rest are mapped.
- **[Operating Systems & Networking](os-networking/index.html)** — the two layers under every
  backend system, scoped to what a working software engineer uses. A 37-lesson map across ten
  phases: the kernel boundary and the latency ladder, processes, threads & scheduling,
  concurrency & synchronization, virtual memory, files, the page cache & `epoll`/`io_uring`,
  network foundations (layers, IP & CIDR, routing & NAT), TCP and congestion control, DNS,
  HTTP/2, TLS 1.3, QUIC & HTTP/3, load balancers & CDNs, WebSockets & gRPC streaming,
  containers & Kubernetes networking, production debugging, and an interview capstone. All thirty-seven
  lessons are live and interactive (37 of 37): all four Phase 0 lessons — why OS & networking
  matter to a backend engineer, the kernel boundary (user space, kernel space & system calls),
  the latency ladder (what every operation costs), and a hands-on lab watching one request
  with `strace`, `ss` & `tcpdump` — then all four Phase 1 lessons, processes (`fork`,
  `exec`, `wait`, exit codes, zombies & orphans), threads, context switches & concurrency
  models (measured switch costs, event loops, goroutines & virtual threads), signals,
  graceful shutdown & PID 1 (`SIGTERM` vs `SIGKILL`, async-signal safety, draining on
  shutdown, why a container's PID 1 drops its stop signal), and CPU scheduling from round robin
  to EEVDF (turnaround vs response, MLFQ, weights & nice, real-time policies, run-queue wait &
  CPU pressure), then all three concurrency lessons, race conditions, atomics & locks
  (lost updates, data races vs race conditions, compare-and-swap, false sharing, spinlocks vs
  futex-based mutexes, reader-writer locks and writer starvation), a build lab on condition
  variables, semaphores & producer–consumer (the `while`-not-`if` rule, stolen and lost
  wakeups, semaphore ordering, signal vs broadcast, bounded queues & backpressure), and
  deadlock, livelock & priority inversion (the four Coffman conditions, lock ordering, wait-for
  graphs and database deadlock detection, ThreadSanitizer lock-order reports, livelock vs
  starvation, unfair mutexes, priority inheritance with PI-futexes), then all four
  memory lessons, virtual memory: address spaces, pages & the TLB (a process's mappings and
  ASLR, four-level page tables, TLB reach and huge pages, `SEGV_MAPERR` vs `SEGV_ACCERR`) and
  page faults, swapping & page replacement (minor vs major faults, demand paging, readahead &
  fault-around, FIFO, LRU & CLOCK and Bélády's anomaly, watermarks & reclaim, thrashing seen
  through refaults & PSI, swap on or off, when huge pages help or hurt), `mmap`, copy-on-write &
  shared memory (shared vs private and file vs anonymous mappings, `read()` vs `mmap()` and RSS vs
  PSS, what `fork` copies and what copy-on-write defers, Redis `BGSAVE` memory and the OOM killer,
  POSIX shared memory, `memfd` and `/dev/shm` limits) and allocation, overcommit & the OOM killer
  (glibc's `brk` and `mmap` paths and the moving mmap threshold, why freed memory stays resident
  and `malloc_trim`, arenas and VIRT vs RSS, the three overcommit modes and `CommitLimit`, where
  `ENOMEM` comes from, OOM badness, `oom_score_adj` and `memory.oom.group`, `memory.high` vs
  `memory.max`, and reading an `OOMKilled`), then all three files & I/O lessons, files, file
  descriptors & pipes (names, inodes and hard vs symbolic links, the descriptor table and shared
  open file descriptions, `O_APPEND` and lost lines, `2>&1` order, `copytruncate` holes and
  deleted-but-open files, pipe capacity, EOF and `SIGPIPE`, `PIPE_BUF`, and the `RLIMIT_NOFILE`
  behind "too many open files") and the page cache, `fsync` & durability (stdio buffers vs dirty
  pages, write-back triggers and dirty-page throttling per cgroup, `fsync` vs `fdatasync` vs
  `O_DSYNC` and why durable appends cost more than overwrites, power cuts on ext4 and the
  write-`fsync`-rename-`fsync(dir)` recipe, the `fsync` error reported once, `O_DIRECT`, and
  group commit with `synchronous_commit`, `innodb_flush_log_at_trx_commit` and `appendfsync`), and
  I/O models: blocking, non-blocking, `epoll` & `io_uring` (`EAGAIN` and short writes, what 10,000
  idle threads cost against one event loop, `select`'s 1024 limit and `poll` vs `epoll_wait` from 10
  to 100,000 descriptors, level- vs edge-triggered and the stranded request, `EPOLLONESHOT`, the
  blocking call that stalls a loop and the thread pools of libuv and nginx, the thundering herd and
  `EPOLLEXCLUSIVE`, and `io_uring`'s rings, batching and seccomp block), plus
  all three network-foundations lessons: layers & encapsulation (Ethernet frames, MAC addresses & ARP,
  the MTU), IP addressing, subnets & CIDR (subnet math, private ranges, IPv6 and sizing a
  VPC), and routing & NAT (longest-prefix match, TTL & `traceroute`, NAT and connection
  tracking, cloud NAT gateway limits, BGP at a glance) — and all four transport lessons,
  sockets (the socket API, the 4-tuple and ephemeral ports, UDP datagrams, Unix domain
  sockets), TCP connections (the three-way handshake, SYN and accept queues, the state
  machine, `TIME-WAIT` and `CLOSE-WAIT`, refused vs timed out vs reset), how TCP stays
  reliable (ACKs, SACK & RACK, retransmission timeouts, flow vs congestion control, slow start,
  Reno, CUBIC & BBR, why warm connections win), and a build lab on tuning & debugging TCP in
  production (Nagle vs delayed ACKs, keepalive & `TCP_USER_TIMEOUT`, accept-queue overflow &
  SYN cookies, `SO_REUSEPORT`, ephemeral-port exhaustion & `TIME-WAIT`) — plus the first five
  application-protocol lessons, DNS: resolution, records & caching (recursive vs authoritative
  servers, the referral walk & QNAME minimisation, A/AAAA/CNAME/MX/TXT records, TTLs & negative
  caching, search lists, `ndots` & resolver timeouts), HTTP/1.1 & HTTP/2: connections, pools &
  multiplexing (keep-alive and the idle-close race, sizing connection pools with Little's law,
  HTTP/2 frames, streams, HPACK and `GOAWAY`, and the TCP head-of-line blocking HTTP/2 kept),
  TLS 1.3: handshake, certificates & trust (the one-round-trip handshake and forward secrecy,
  chains of trust and missing intermediates, SAN-only names and shrinking certificate lifetimes,
  resumption, 0-RTT replay, SNI & ECH, the hybrid post-quantum key share), QUIC & HTTP/3
  (why a transport on UDP, Alt-Svc and HTTPS-record discovery, the one-round-trip handshake and
  0-RTT, Initial padding and the amplification limit, streams without head-of-line blocking,
  connection IDs and migration, TCP fallback, CPU and UDP-buffer costs), load balancers,
  reverse proxies & CDNs (layer 4 vs layer 7 and why gRPC connections pin load, round robin,
  least connections & power of two choices, consistent hashing, health checks, retries &
  draining, `X-Forwarded-For` and the PROXY protocol, anycast, request collapsing &
  stale-while-revalidate), and long-lived connections: WebSockets, SSE & gRPC streaming (the
  upgrade handshake and frame masking byte by byte, hop-by-hop headers through proxies, idle
  timeouts, close code 1006 and heartbeats, SSE delayed by compression and resumed with
  `Last-Event-ID`, reconnect storms and full jitter, gRPC trailers, `MAX_CONNECTION_AGE` and
  `GOAWAY`, keepalive enforcement and `too_many_pings`, slow readers and backpressure),
  namespaces & cgroups: how containers work (one container seen from inside and from the host,
  the eight namespace types one `unshare` at a time, user namespaces and rootless containers, the
  cgroup v2 tree and its no-internal-process rule, `cpu.max` throttling a service that uses a
  third of its limit and what `cpu.max.burst`, a larger limit and a shorter period do about it,
  `nr_throttled` against `nr_periods`, overlayfs copy-up, whiteouts and opaque directories, a
  container built by hand with `pivot_root`, and what `nproc`, `/proc/meminfo` and `--privileged`
  show about the shared kernel), container & Kubernetes networking (a two-node cluster built from network namespaces: veth
  pairs, bridges and what a CNI plugin does, host-gw routes vs a VXLAN overlay, the overlay's
  50-byte MTU tax and path MTU black holes, a ClusterIP as kube-proxy's DNAT rules and
  conntrack, `br_netfilter` and replies that skip the NAT, NodePort source NAT and
  `externalTrafficPolicy`, endpoints leaving under open connections, iptables vs nftables
  measured at 20,000 Services), and a build lab on performance debugging (one toy service with four
  problems found in turn: the USE method's utilization, saturation and errors per resource, PSI
  and `vmstat` `r` with its traps, `perf record -F 999 -g` and a flame graph drawn from real
  folded stacks, a linear scan replaced for 3.09× the throughput, an off-CPU profile in
  `bpftrace` that charges a futex wait and journal commits inside `fdatasync` to their stacks,
  `runqlat` at 4 and 32 threads on 8 CPUs, and a million system calls counted at 37 ns each by
  eBPF against 376× slower under `strace`) — and all three interview-capstone lessons: a build lab on what
  happens when you type a URL, end to end (one request followed through a client, a NAT router,
  a name server and nginx in front of an app: `getaddrinfo`, `nsswitch.conf` and parallel A/AAAA
  queries, the route and ARP, a non-blocking `connect`, the TCP and TLS 1.3 handshakes decrypted
  packet by packet with the hybrid post-quantum key share, ALPN and the HTTP/2 preface, NAT seen
  through conntrack, nginx's edge-triggered `epoll` loop, upstream keep-alive and
  `X-Forwarded-For`, `curl -w` stages and the four round trips of a cold request, connection
  reuse and slow start, HTTP/3 saving one round trip, and how to structure the interview answer),
  and a build lab of production debugging scenarios (five tickets reproduced on one server, one
  client and five memory-capped containers: a server at 100% CPU with zero voluntary context
  switches, 1.47 million system calls a second and 500 `CLOSE-WAIT` sockets from a level-triggered
  `epoll` loop that never closed on end of file, "too many open files" traced to 1,018 descriptors
  on one log and the `accept` spin after the wall, refused vs reset vs timed out sorted by what came
  back on the wire — an RST, an ICMP error, linear SYN backoff, and a crash that sends a FIN —
  `EADDRNOTAVAIL` after 199 new connections on 200 ports held in `TIME-WAIT`, and exit code 137
  read against `memory.events`, `OOMKilled` and clean vs dirty page cache), and the interview
  question bank (the five probes an answer has to survive — define, mechanism, cost, failure,
  boundary — walked through for process vs thread; current answers with their boundaries for
  the machine and the wire; HTTP/1.1 vs HTTP/2 vs HTTP/3 under one lost packet; a dated register
  of answers that went stale, from `tcp_tw_recycle` and the 128 backlog to CFS, two-round-trip TLS
  and cgroup v1; wording to avoid; and a script that reads the defaults from a running kernel,
  where `listen(8192)` got 4,096, `TIME-WAIT` kept 57 s with `tcp_fin_timeout` at 10, and `epoll`
  refused a regular file with `EPERM`).

## How to use

Open the [live site](https://tolamson.github.io/interview-prep/) on any device and click into
a course. Each lesson is a single self-contained HTML page — many diagrams are interactive
(press **Play** or step through with **Next**). On a phone, use **Add to Home Screen** for
one-tap access.

## Notes

- **Original material.** Problem names (and LeetCode numbers) are referenced only as
  well-known identifiers; every explanation, diagram, and line of code is written from
  scratch. Not affiliated with any paid course.
- **No build step.** Pure HTML/CSS/JS with fonts from Google Fonts; nothing to install.
  Hosted via GitHub Pages from the `main` branch root.

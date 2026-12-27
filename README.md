<img alt="Swamil Randive header" src="https://capsule-render.vercel.app/api?type=waving&color=0:121413,100:c6f432&height=200&section=header&text=Swamil%20Randive&fontSize=48&fontColor=e9ece8&fontAlignY=38&desc=Backend%20%C2%B7%20Distributed%20Systems%20%C2%B7%20AI&descSize=16&descAlignY=58&descColor=e9ece8" width="100%" />

<p align="center">
  <img alt="Backend Engineering, Distributed Systems, Storage Engines and Messaging, Software Architecture, AI, Computer Vision" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=20&pause=1200&color=C6F432&center=true&vCenter=true&width=620&lines=Backend+Engineering;Distributed+Systems;Storage+Engines+%26+Messaging;Software+Architecture;Artificial+Intelligence;Computer+Vision" />
</p>

<p align="center">
Computer Science Engineer · Software Developer · M.Sc. student at the University of Siegen
</p>

<p align="center">
  <img alt="Profile views" src="https://komarev.com/ghpvc/?username=swamil-5504&label=PROFILE+VIEWS&color=c6f432&style=flat-square&labelColor=121413" />
  <img alt="Followers" src="https://img.shields.io/github/followers/swamil-5504?label=FOLLOWERS&style=flat-square&color=c6f432&labelColor=121413" />
  <img alt="BLACKBOX stars" src="https://img.shields.io/github/stars/swamil-5504/BLACKBOX?label=BLACKBOX%20STARS&style=flat-square&color=c6f432&labelColor=121413" />
  <img alt="Location: Siegen, DE" src="https://img.shields.io/badge/LOCATION-Siegen%2C%20DE-c6f432?style=flat-square&labelColor=121413" />
</p>

I'm a backend engineer who likes understanding systems from the inside out. I build things from first principles (logs, sockets, protocols, coordination) so I know *why* production systems behave the way they do, not just how to use them.

---

## ⚡ Currently

- ✅ Shipped **[BLACKBOX](https://github.com/swamil-5504/BLACKBOX)**, a Kafka-inspired, **replicated** message broker in plain Java: segmented logs, leader/follower replication with ISR and high watermark, automatic leader election and failover, idempotent producers, consumer groups, and a React console
- ⚽ Building **[Football Director](https://github.com/swamil-5504/football-director)**, a football management simulator with its own event-by-event match engine, in Java 25, Spring Boot and React
- 👕 Building **[StyleMe](https://github.com/swamil-5504/StyleMe)**, a digital wardrobe app that recommends outfits only from clothes you own
- 🚌 Contributing to **[OpenTripPlanner](https://github.com/opentripplanner/OpenTripPlanner)**: GTFS-Realtime and GBFS v3 fixes merged upstream
- 🧭 Next on BLACKBOX: a Raft-based controller, partition reassignment and TLS
- 🎓 M.Sc. Informatik (Complex and Intelligent Software Systems) at the **University of Siegen**
- 📚 Going deeper into distributed systems, storage engines and computer vision

---

## 🚀 Featured project

<p align="center">
  <a href="https://github.com/swamil-5504/BLACKBOX">
    <img alt="BLACKBOX repository card" src="./profile/pin-blackbox.svg" />
  </a>
</p>

**[BLACKBOX](https://github.com/swamil-5504/BLACKBOX)** is a Kafka-inspired, replicated message broker built from scratch in Java 25: no messaging framework, just Java NIO, TCP sockets and JSON. It started as a single append-only log and is now a fault-tolerant three-broker cluster that keeps accepting and serving data when a broker dies, with a web console to watch it happen.

<p align="center">
  <a href="https://github.com/swamil-5504/BLACKBOX">
    <img alt="BLACKBOX web console showing a healthy three-broker cluster under load" src="https://raw.githubusercontent.com/swamil-5504/Blackbox/master/docs/screenshots/overview-dark.png" width="100%" />
  </a>
</p>

**What it does**

- **Storage engine:** segmented append-only logs with sparse offset indexes, a CRC32C checksum on every record, recovery that truncates torn writes after a crash, and time- and size-based retention
- **Replication:** every partition has a leader and followers; followers long-poll the leader, the leader tracks the **in-sync replica set (ISR)** and a **high watermark**, and consumers only ever see committed records
- **Durability levels:** `acks=0`, `acks=1` or `acks=all` with `min.insync.replicas`; an `acks=all` write is acknowledged only once every in-sync replica has it
- **Failover:** a majority-gated controller detects dead brokers through heartbeats, elects a new leader from the ISR and bumps the **leader epoch**; a returning broker truncates divergent records and catches up before rejoining
- **Producers:** key-hash (murmur2) or round-robin partitioning, forwarding to the leader, and **idempotent retries** via producer IDs and sequence numbers, so retries never duplicate data
- **Consumer groups:** membership, heartbeats and session timeouts, automatic rebalancing, assignment-aware fetching and persisted offsets (at-least-once)
- **Operations:** a JSON management API and a **React console** on every broker (cluster health, live throughput, partition replicas and lag, topics, message browser, consumer groups, event log) that fails over to another broker by itself
- **Tested for real:** JUnit integration tests start real three-broker clusters in-process and kill leaders to prove nothing committed is lost

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#121413','primaryTextColor':'#e9ece8','primaryBorderColor':'#c6f432','lineColor':'#c6f432','secondaryColor':'#1d201e','tertiaryColor':'#1d201e','clusterBkg':'#1d201e','clusterBorder':'#c6f432','fontFamily':'monospace'}}}%%
flowchart LR
    P[Producers] -->|"PUBLISH acks=all"| L1
    CG[Consumer groups] -->|"FETCH committed only"| L1
    UI[React console] -->|HTTP JSON| B3

    subgraph Cluster["3-broker cluster"]
        direction TB
        B1["broker-1<br/>controller"]
        L1["orders-0<br/>leader · epoch 3"]
        B2["broker-2"]
        F2["orders-0<br/>follower"]
        B3["broker-3"]
        F3["orders-0<br/>follower"]
        B1 --- L1
        B2 --- F2
        B3 --- F3
        F2 -->|REPLICA_FETCH| L1
        F3 -->|REPLICA_FETCH| L1
        B1 -.->|"heartbeats · metadata · leader election"| B2
        B1 -.-> B3
    end

    subgraph Disk["Inside each replica"]
        direction TB
        S[("segments + offset index<br/>CRC32C records")]
        HW["high watermark = min ISR log end"]
    end
    L1 -.-> Disk
```

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#121413','primaryTextColor':'#e9ece8','primaryBorderColor':'#c6f432','lineColor':'#c6f432','actorBkg':'#121413','actorTextColor':'#e9ece8','actorBorder':'#c6f432','signalColor':'#c6f432','signalTextColor':'#e9ece8','noteBkgColor':'#1d201e','noteTextColor':'#e9ece8','noteBorderColor':'#c6f432','fontFamily':'monospace'}}}%%
sequenceDiagram
    participant C as Producer
    participant L as Leader
    participant F as Followers (ISR)
    participant K as Controller
    C->>L: PUBLISH acks=all
    L->>L: append at offset n, epoch e
    F->>L: REPLICA_FETCH (pull)
    L-->>F: record n
    F->>L: next fetch acknowledges n
    L->>L: high watermark passes n
    L-->>C: OK offset n
    Note over L: leader dies
    K->>K: heartbeats time out, elect a new leader from the ISR, epoch e+1
    K-->>F: UPDATE_METADATA
    C->>F: retry on new leader (idempotent, no duplicates)
```

---

## 🛠️ More projects

| Project | What it is | Stack |
|---|---|---|
| **[Football Director](https://github.com/swamil-5504/football-director)** | Football management simulator that runs on your own PC: 408 real clubs in 24 divisions, a match engine where tactics decide games through what players do on the pitch, transfers, scouting, training, youth academies, European competitions, a board that sacks failing managers, and a trophy cabinet | Java 25, Spring Boot, PostgreSQL, React, TypeScript |
| **[StyleMe](https://github.com/swamil-5504/StyleMe)** | Digital wardrobe and personal stylist: photo background removal, automatic colour and category detection, and outfit suggestions with explained scores | Expo / React Native, TypeScript, Python |

<p align="center">
  <a href="https://github.com/swamil-5504/football-director">
    <img alt="Football Director: a live match with commentary and momentum" src="https://raw.githubusercontent.com/swamil-5504/football-director/main/docs/screenshots/live-match.png" width="100%" />
  </a>
</p>

---

## 🌍 Open source

**[OpenTripPlanner](https://github.com/opentripplanner/OpenTripPlanner)**, the open-source multimodal trip planner used by transit agencies across Europe and North America:

| PR | What | Status |
|---|---|---|
| [#8302](https://github.com/opentripplanner/OpenTripPlanner/pull/8302) | Reject GTFS-RT `NEW` trips with an unknown route and no MFDZ agency id | ✅ Merged |
| [#8290](https://github.com/opentripplanner/OpenTripPlanner/pull/8290) | Fix GBFS v3 `last_updated` timestamp conversion | ✅ Merged |
| [#8346](https://github.com/opentripplanner/OpenTripPlanner/pull/8346) | Map rental URIs and available-until for GBFS v3 free-floating vehicles | ✅ Merged |
| [#8318](https://github.com/opentripplanner/OpenTripPlanner/pull/8318) | Keep road-class bicycle safety on German roundabouts | 🔄 Open |

---

## 💼 Experience

| Role | Company | When | Stack | Highlights |
|---|---|---|---|---|
| Product Engineer Intern | **Allstate India** | Feb – Jul 2026 | Java, Spring Boot, React | Full-stack product engineering |
| Software Engineering Intern | **ThriveStack.ai** | Sep – Dec 2025 | Go, gRPC, GraphQL, ClickHouse | **42%** query performance improvement |
| Backend Engineer Intern | **GoQuant** | Jun – Sep 2025 | FastAPI, OEMS backend, FIX protocol | Trading-system backend work |

---

## 🧰 Tech

<p>
  <img alt="Tech stack icons" src="https://skillicons.dev/icons?i=cpp,java,py,go,js,spring,fastapi,react,graphql,postgres,mysql,docker,linux,git,gradle&theme=dark" />
</p>
<p>
  <img alt="ClickHouse" src="https://img.shields.io/badge/ClickHouse-121413?style=flat-square&logo=clickhouse&logoColor=c6f432" />
  <img alt="FIX Protocol" src="https://img.shields.io/badge/FIX%20Protocol-121413?style=flat-square&logoColor=c6f432" />
  <img alt="Java NIO" src="https://img.shields.io/badge/Java%20NIO-121413?style=flat-square&logo=openjdk&logoColor=c6f432" />
  <img alt="TCP Networking" src="https://img.shields.io/badge/TCP%20Networking-121413?style=flat-square&logoColor=c6f432" />
  <img alt="gRPC" src="https://img.shields.io/badge/gRPC-121413?style=flat-square&logoColor=c6f432" />
</p>

**Where I'm strongest:** backend services (Java/Spring Boot, Go, Python/FastAPI), data-heavy query paths (ClickHouse, GraphQL), low-level systems work (storage, sockets, protocols), and financial-systems integration (FIX).

---

## 📊 GitHub stats

<p align="center">
  <img alt="GitHub stats" height="170" src="./profile/stats.svg" />
  <img alt="Top languages" height="170" src="./profile/top-langs.svg" />
</p>

<p align="center">
  <img alt="GitHub streak stats" src="https://streak-stats.demolab.com?user=swamil-5504&hide_border=true&background=121413&ring=c6f432&fire=c6f432&currStreakLabel=c6f432&sideLabels=e9ece8&currStreakNum=e9ece8&sideNums=e9ece8&dates=98a09a" />
</p>

---

## 📫 Contact

<p align="center">
  <a href="https://www.linkedin.com/in/swamil-randive-00070a246/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-121413?style=for-the-badge&logo=linkedin&logoColor=c6f432" /></a>
  <a href="mailto:swamilrandive47@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-121413?style=for-the-badge&logo=gmail&logoColor=c6f432" /></a>
  <a href="https://github.com/swamil-5504"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-121413?style=for-the-badge&logo=github&logoColor=c6f432" /></a>
</p>

<img alt="Footer" src="https://capsule-render.vercel.app/api?type=waving&color=0:121413,100:c6f432&height=100&section=footer" width="100%" />

<img alt="Swamil Randive header" src="https://capsule-render.vercel.app/api?type=waving&color=0:121413,100:c6f432&height=200&section=header&text=Swamil%20Randive&fontSize=48&fontColor=e9ece8&fontAlignY=38&desc=Backend%20%C2%B7%20Distributed%20Systems%20%C2%B7%20AI&descSize=16&descAlignY=58&descColor=e9ece8" width="100%" />

<p align="center">
  <img alt="Backend Engineering, Distributed Systems, Storage Engines and Messaging, Software Architecture, AI, Computer Vision" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=20&pause=1200&color=C6F432&center=true&vCenter=true&width=620&lines=Backend+Engineering;Distributed+Systems;Storage+Engines+%26+Messaging;Software+Architecture;Artificial+Intelligence;Computer+Vision" />
</p>

<p align="center">
Computer Science Engineer · Software Developer · Master's student at the University of Siegen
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

- 🔨 Building **[BLACKBOX](https://github.com/swamil-5504/BLACKBOX)**, a Kafka-inspired message broker in plain Java. Next up: heartbeats, reconnection, metadata sync, then replication.
- 🎓 Pursuing my Master's at the **University of Siegen**
- 📚 Going deeper into distributed systems, storage engines and computer vision

---

## 🚀 Featured project

<p align="center">
  <a href="https://github.com/swamil-5504/BLACKBOX">
    <img alt="BLACKBOX repository card" src="https://github-readme-stats.vercel.app/api/pin/?username=swamil-5504&repo=BLACKBOX&show_owner=false&hide_border=true&bg_color=121413&title_color=c6f432&icon_color=c6f432&text_color=e9ece8" />
  </a>
</p>

**[BLACKBOX](https://github.com/swamil-5504/BLACKBOX)** is a Kafka-inspired message broker built from scratch in Java, using only Java NIO and TCP sockets (no messaging framework). It started as a single-node log and has grown into a multi-broker system.

**What it does today**

- **Storage:** append-only binary partition logs on `FileChannel`, with offset recovery and topic discovery on restart
- **Messaging:** topics with configurable partitions, a round-robin producer, and offset-based consumers
- **Consumer groups:** membership, topic subscriptions, round-robin partition assignment, and **automatic rebalancing** when consumers join or leave
- **Safety:** assignment-aware fetching, so a consumer can only read partitions it owns, plus validated, persistent per-group committed offsets (at-least-once consumption)
- **Protocol:** newline-delimited JSON over TCP, with a thread per client
- **Multi-broker networking:** shared cluster config, separate client and internal ports, a validated handshake (broker ID and cluster name), startup retries, persistent peer connections and PING/PONG

**Honest status:** the networking foundation is in place; metadata sync, replication, leader election and failover are the next steps.

```mermaid
flowchart LR
    P[Producers] -->|JSON over TCP| B1
    CG[Consumer Groups] -->|JSON over TCP| B1

    subgraph Cluster["Cluster: blackbox-local"]
        direction LR
        B1[Broker 1] <-->|"internal port<br/>handshake + PING/PONG"| B2[Broker 2]
        B2 <--> B3[Broker 3]
        B1 <--> B3
    end

    subgraph Broker["Inside a broker"]
        direction TB
        TM[Topic Manager] --> L[("Partition logs<br/>append-only")]
        GM[Group Manager] --> PA[Assignment and rebalancing]
        OM[Offset Manager] --> O[("Committed offsets<br/>JSON")]
    end

    B1 -.-> Broker
```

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
  <img alt="GitHub stats" height="170" src="https://github-readme-stats.vercel.app/api?username=swamil-5504&show_icons=true&hide_border=true&bg_color=121413&title_color=c6f432&icon_color=c6f432&text_color=e9ece8&rank_icon=github&include_all_commits=true&count_private=true" />
  <img alt="Top languages" height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=swamil-5504&layout=donut-vertical&hide_border=true&bg_color=121413&title_color=c6f432&text_color=e9ece8" />
</p>

<p align="center">
  <img alt="GitHub streak stats" src="https://streak-stats.demolab.com?user=swamil-5504&hide_border=true&background=121413&ring=c6f432&fire=c6f432&currStreakLabel=c6f432&sideLabels=e9ece8&currStreakNum=e9ece8&sideNums=e9ece8&dates=98a09a" />
</p>

---

## 📈 BLACKBOX live activity

<p align="center">
  <img alt="Last commit" src="https://img.shields.io/github/last-commit/swamil-5504/BLACKBOX?label=LAST%20COMMIT&style=flat-square&color=c6f432&labelColor=121413" />
  <img alt="Commit activity" src="https://img.shields.io/github/commit-activity/m/swamil-5504/BLACKBOX?label=COMMITS%20%2F%20MONTH&style=flat-square&color=c6f432&labelColor=121413" />
  <img alt="Top language" src="https://img.shields.io/github/languages/top/swamil-5504/BLACKBOX?label=LANGUAGE&style=flat-square&color=c6f432&labelColor=121413" />
  <img alt="Repo size" src="https://img.shields.io/github/repo-size/swamil-5504/BLACKBOX?label=REPO%20SIZE&style=flat-square&color=c6f432&labelColor=121413" />
</p>

---

## 📫 Contact

<p align="center">
  <a href="https://www.linkedin.com/in/swamil-randive-00070a246/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-121413?style=for-the-badge&logo=linkedin&logoColor=c6f432" /></a>
  <a href="mailto:swamilrandive47@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-121413?style=for-the-badge&logo=gmail&logoColor=c6f432" /></a>
  <a href="https://github.com/swamil-5504"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-121413?style=for-the-badge&logo=github&logoColor=c6f432" /></a>
</p>

<img alt="Footer" src="https://capsule-render.vercel.app/api?type=waving&color=0:121413,100:c6f432&height=100&section=footer" width="100%" />

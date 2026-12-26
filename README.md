# SwiftTorrent — Go BitTorrent client

A peer-to-peer networking project exploring decentralized file downloads with the BitTorrent protocol. The imported implementation and its original documentation are preserved in the project folder.

## What the project explores

- Single- and multi-file downloads, piece management and direct-to-disk storage
- UDP and HTTP tracker communication, peer discovery and reconnection
- Resuming existing downloads and avoiding redundant pieces

## Architecture

```mermaid
flowchart LR
    T[Torrent metadata] --> C[Go client]
    C <--> R[Tracker]
    C <--> P[Peers]
    P --> D[Local piece storage]
```

## Source and demo

- [Implementation folder](./swiftTorrentMaster/)
- [Original README, run instructions and development notes](./swiftTorrentMaster/README.md)

The original README links to the upstream project; see its attribution and instructions before running. Use only torrents you have permission to download. No hosted demo has been verified.

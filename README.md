# Lab 2 — Logical Clocks & Replication (3 Nodes)

## Description
Simple distributed key-value store with **Lamport clocks** and replication across 3 AWS EC2 nodes (A, B, C).  
Supports:
- `PUT(key, value)` — updates with Lamport timestamp.
- `GET(key)` — read value.
- `Status` — node state.

Conflicts resolved with **Last-Writer-Wins** (Lamport + origin).

## Run Nodes
On each node (Ubuntu 22.04):

```bash
python3 node.py --id <A|B|C> --port <8000|8001|8002> --peers <peer1>,<peer2>

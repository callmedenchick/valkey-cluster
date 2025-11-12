# Valkey Cluster Sandbox

Lightweight setup for a three-node Valkey cluster using Docker Compose.

## Quick start

```bash
docker compose up -d
```

All shards (6379–6381) and the cluster bus (16379–16381) become available on localhost. The `valkey-cluster-init` helper container resets any previous state and links the nodes into a single cluster.

## Interact with the cluster

Use any node; port 6379 is the first shard and handy for quick checks:

```bash
valkey-cli -c -p 6379 cluster info
valkey-cli -c -p 6379 cluster slots
```

Shut everything down when done:

```bash
docker compose down -v
```

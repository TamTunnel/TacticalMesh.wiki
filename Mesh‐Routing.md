# Mesh Routing

## Overview

Apache TacticalMesh implements Level 2 Multi-Hop Smart Routing, enabling nodes to relay heartbeats and commands through mesh peers when direct controller connectivity is lost.

## How It Works

1. **Direct Failure Detection**: When heartbeat to controller fails
2. **Route Discovery**: Node broadcasts ROUTE_REQUEST to peers
3. **Path Selection**: Best route chosen (fewest hops, lowest RTT)
4. **Message Relay**: Heartbeat wrapped in RelayMessage, sent via peer
5. **Controller Delivery**: Relay node forwards to controller via HTTP

## Configuration

```yaml
mesh:
  enabled: true
  listen_port: 7777
  heartbeat_interval_seconds: 10
  peer_timeout_seconds: 30
  route_cache_ttl_seconds: 60
  max_hops: 5
  peers:
    - node_id: tactical-node-002
      address: 192.168.10.102
      port: 7777
```

## Key Classes

- `MeshRouter`: Route discovery and message relay
- `RoutePath`: Represents path to destination
- `RelayMessage`: Wrapper for relayed data

## Protocol Messages

| Type | Code | Purpose |
|------|------|---------|
| ROUTE_REQUEST | 0x04 | Ask peers for routes |
| ROUTE_RESPONSE | 0x05 | Reply with path info |
| RELAY_DATA | 0x06 | Wrapped message for relay |
| RELAY_ACK | 0x07 | Delivery confirmation |
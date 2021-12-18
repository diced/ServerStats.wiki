# Configuration

## Options

### Root
* [`interval`](Configuration#interval)

### logs
* [`write-log`](Configuration#write-log)
* [`write-logs`](Configuration#write-logs)

### pushable
* [`player-count`](Configuration#player-count)
* [`free-memory`](Configuration#free-memory)
* [`max-memory`](Configuration#max-memory)
* [`total-memory`](Configuration#total-memory)
* [`tps`](Configuration#tps)
* [`mspt`](Configuration#mspt)
* [`cpu`](Configuration#cpu)
* [`loaded-chunks`](Configuration#loaded-chunks)
* [`entity-count`](Configuration#entity-count)
* [`disk-space`](Configuration#disk-space)
* [`packets`](Configuration#packets)
* [`gc`](Configuration#gc)
* [`threads`](Configuration#threads)
* [`uptime`](Configuration#uptime)

### web-server
* [`hostname`](Configuration#hostname)
* [`port`](Configuration#port)
* [`route`](Configuration#route)


## Descriptions
### `player-count`
The online player count
### `free-memory`
Free memory in JVM
### `max-memory`
Max memory in JVM
### `total-memory`
Total memory allocated to JVM
### `tps`
Ticks per-second (usually 20)
### `mspt`
Milliseconds per-tick (usually below 50ms for good perf)
### `cpu`
CPU Percentage
### `loaded-chunks`
Loaded chunks in each world
### `entity-count`
Entity count in each world
### `disk-space`
Disk space that each world is using
### `packets`
Packets that are being sent to clients and being read from clients
### `gc`
The time it took to do the last GC
### `threads`
The amount of JVM threads
### `uptime`
The uptime of the server

## Default/Example Config
```conf
interval=15000
logs {
  write-log="Wrote stats"
  write-logs=false
}
pushable {
  cpu=true
  disk-space=true
  entity-count=true
  free-memory=true
  gc=true
  loaded-chunks=true
  max-memory=true
  mspt=true
  packets=true
  player-count=true
  threads=true
  total-memory=true
  tps=true
  uptime=false
}
web-server {
  hostname="0.0.0.0"
  port=8000
  route="/metrics"
}
```
tick-cluster is a utility located in the `scripts/` directory that allows you to quickly spin up a Ringpop cluster of arbitrary size and test basic failure modes.

To use tick-cluster, simply run:

```
./scripts/tick-cluster <size-of-cluster>
```

tick-cluster will spawn a child process for each node in the cluster. They will bootstrap themselves using an auto-generated `hosts.json` bootstrap file and converge on a single membership list within seconds.

Commands can be executed on the entire cluster or on individual nodes. Press the `h` or `?` keys while tick-cluster is running to see which commands are available.
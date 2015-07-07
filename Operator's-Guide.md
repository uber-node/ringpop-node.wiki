As an operator, you'll want to know how to configure and monitor ringpop in production. Below are some of the ways to help you achieve unparalleled operational mastery:

## Stats
ringpop emits stats using the `statsd` client provided to its constructor. All stats listed below are relative to a `ringpop.<hostPort>` prefix.

**Counts**
* `full-sync` - the full membership state is disseminated during gossip
* `join.recv` - a join request is received
* `membership-update.alive` - a member becomes alive
* `membership-update.faulty` - a member becomes faulty
* `membership-update.new` - a new member is added
* `membership-update.suspect` - a member becomes suspect
* `ping.recv` - a ping is received
* `ping.send` - a ping is sent
* `ping-req.recv` - a ping-req is received
* `ping-req.send` - a ping is sent
* `requestProxy.retry.aborted` - a proxied request retry is aborted
* `requestProxy.retry.attempted` - a proxied request retry is attempted
* `requestProxy.retry.failed` - a proxied request is retried up to the maximum number of retries and fails
* `requestProxy.retry.reroute.local` - a proxied request is rerouted to a local handler
* `requestProxy.retry.reroute.remote` - a proxied request is rerouted to a remote node
* `requestProxy.retry.succeeded` - a proxied request is retried and succeeds

**Gauges**
* `changes.apply` - number of changes applied when disseminated during gossip
* `changes.disseminate` - number of changes to disseminate during gossip
* `checksum` - the membership checksum (recomputed after membership change)
* `max-piggyback` - max number of times a change is disseminated during gossip
* `num-members` - number of members in membership (emitted when membership is updated)

**Timers**
* `compute-checksum` - time it takes to compute checksum
* `join-time` - the time it takes for a join process to complete
* `ping` - response times of a ping
* `ping-req` - response times of a ping-req
* `ping-req.other-members` - the number of random members select for a ping-req (NOTE: This will be changed to a gauge)
* `ping-req-ping` - response times of a ping sent in response to a ping-req received
* `protocol-delay` - the expected delay of the protocol period
* `protocol-frequency` - the actual delay of the protocol period taking into account gossip response times
* `updates` - the number of updates processed during the last membership update (NOTE: This will be changed to a gauge)

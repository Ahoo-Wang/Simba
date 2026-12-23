# AGENTS.md — simba-zookeeper

Zookeeper backend (`ZookeeperLeaseBackend`). Root rules in [../AGENTS.md](../AGENTS.md) also apply.

## Wire Contract

- One raw `ZooKeeper` client per session, never reconnected to another session; `SessionId` = zk session id as 16 hex
  digits.
- Leases are ephemeral `/simba/leases/{name}`, owner = `ephemeralOwner`, token = `czxid` (strictly increasing, not
  consecutive). Members are ephemeral `/simba/groups/{g}/{sid}`. Group names follow the `LeaseName` rules.
- A local watchdog closes a session no keep-alive started within `lease`.
- A keep-alive `sync`s through the leader before its reads (a follower cut off from the leader still answers reads),
  and remaining is `min(lease, 5/12 × negotiated timeout)`: the leader may have last seen the session a client ping
  interval plus a leader ping earlier (needs the servers' `minSessionTimeout` ≥ 2 ticks).
- `connectionTimeout` defaults to the default renew interval.
- A disconnected client fails `keepAlive` / `acquire`; a zk-expired one is `Expired`, and so is a `CONNECTIONLOSS` of a
  closing client (Zookeeper fails requests that way while closing, before the state turns `CLOSED`).
- A name is a keep-alive candidate from before its create is sent (under the session's send lock, so a keep-alive read
  sent earlier cannot drop it); keep-alive reports candidates the session owns and forgets the others.
- Releases of a session are serialized (the `czxid` check and the delete are not atomic).
- Lease paths of a batch are validated before any request.
- `members` reads through the client of the session that last joined or left the group here (its own change is ordered;
  else the reader), `sync`s first (no barrier on the leader, which answers it locally), then leaves a children watch
  (an exists watch on a missing group).
- A closed backend opens no session.
- Security: every client adds `authInfo` and uses `clientConfig`; every node the backend creates gets `aclProvider`'s
  ACL (default open; existing parents keep theirs, also when the backend may not create in their parent: `NoAuth` on an
  existing ancestor is ignored).

## Testing

- Verify with `./gradlew simba-zookeeper:check` (uses embedded Curator `TestingServer`; no Docker required).

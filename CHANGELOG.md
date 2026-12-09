# Changelog

## v4

Module path is `github.com/netcracker/qubership-core-lib-go-dbaas-mongo-client/v4`.
The major version was incremented because driver `go.mongodb.org/mongo-driver/v2` is incompatible with code base written against `go.mongodb.org/mongo-driver` v1.

### Breaking

- Import this library as `/v4`. A require of `/v3` does not see this release.
- MongoDB driver is `go.mongodb.org/mongo-driver/v2` v2.10.1. Import `mongo`, `mongo/options` and `bson` from that module, not from `go.mongodb.org/mongo-driver`. The driver's own list of breaking changes is [Migrating from 1.x to 2.0](https://github.com/mongodb/mongo-go-driver/blob/v2.10.1/docs/migration-2.0.md). The same notes are on [Upgrade Driver Versions](https://www.mongodb.com/docs/drivers/go/current/reference/upgrade/).
- `Database.GetMongoDbClient` takes `...*options.ClientOptions` from driver v2.
- `MongoDbClient.GetMongoDatabase` returns `*mongo.Database` from driver v2.
- A failed ping refreshes the password on `*auth.Error`, including one wrapped in `mongo.CommandError` with another code, and on command code 18. Any other ping error leaves the cached password in place.
- URI option `socketTimeoutMS` is ignored by driver v2. Use `timeoutMS` or a context deadline.

`NewClient`, `ServiceDatabase`, `TenantDatabase` and the `Database` methods keep the same names and the same roles.

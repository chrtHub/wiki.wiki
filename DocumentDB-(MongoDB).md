## DocumentDB 

* [Developer Guide](https://docs.aws.amazon.com/documentdb/latest/developerguide/what-is.html)
```js
var result = db.runCommand({connectionStatus : 1}); // see current user info
print(JSON.stringify(result, null, 2));

show users
show roles

show databases
use my-database

show collections
db.my-collection.find() # finds all documents

cls // equivalent to CMD+K
```

### Clusters, volumes, instances
* A **Cluster** has **databases** which have **collections** which have **documents** in `json` format stored as `bson`
* A **cluster** contains **cluster volumes** and **cluster instances**
* **Cluster volume** - a single cloud-native storage volume which stores up to 128TiB in 3-AZ, 6-way replicated storage
* **Cluster instances** - can be of different instance classes and provisioned/terminated as needed
  * a cluster has one **primary instance** which does all the writes
  * a cluster can have up to 15 read-only **replica instances**

### Indexes and Performance
* [Indexes on DocumentDB](https://aws.amazon.com/blogs/database/how-to-index-on-amazon-documentdb-with-mongodb-compatibility/)
```js
// list indexes
db.conversations.getIndexes()

// create index
db.conversations.createIndex({"user_db_id": 1, "created_at": -1})
```

### Users and RBAC
* **Users** - a cluster has two permanent users by default:
  * `serviceadmin` - provides AWS the ability to manage the cluster
  * "primary" - has `root` role irrevocably, can perform admin tasks and create additional users with roles
* **RBAC** - allow a user limited access such as "read-only" or access to only specific databases within a cluster
  * User - entity that can authenticate to a database and perform operations
  * Password - secret used to authenticate a user
  * Role - authorizes a user to perform actions on one or more databases
  * Admin Database - the database in which users are stored and authorized against
  * Database (`db`) - the namespace within a cluster that contains collections for storing documents
* Built-in Roles - roles with predefined sets of actions
  * [Full list](https://docs.aws.amazon.com/documentdb/latest/developerguide/role_based_access_control.html#role_based_access_control-built_in_roles)
  * Database User, common roles - `read`, `readWrite`
  * Cluster User, common roles - `readAnyDatabase`, `readWriteAnyDatabase`
* User-defined Roles - roles that can be assigned actions
  * Create a role by defining both `resource` (`db` and `collection`) and `actions`
    * [Actions list](https://docs.aws.amazon.com/documentdb/latest/developerguide/role_based_access_control.html#role_based_access_control-built_in_roles) (within the built-in roles list)
  * Grant role(s) to user(s)

### CHRT's users and roles
* 4 roles as of `2023-04-21`:
  * `serviceadmin` - admin, used by DocumentDB service
  * `chrtDocDb` - admin, can perform any action
  * `dev-aaron` - prevented from dropping a collection or index
  * `app-server` - prevented from creating or dropping a collection or index
```js
// to see full list of actions per role, use this script:
use admin
let roleDetails = db.getRole("custom-writeAnyDatabase-noDropCollOrIndex", {showPrivileges: true})
JSON.stringify(roleDetails, null, 2)
```
```js
// list of user roles as of 2023-04-21
[
  {
    _id: 'serviceadmin',
    user: 'serviceadmin',
    db: 'admin',
    roles: [
      {
        db: 'admin',
        role: 'root'
      }
    ]
  },
  {
    _id: 'chrtDocDB',
    user: 'chrtDocDB',
    db: 'admin',
    roles: [
      {
        db: 'admin',
        role: 'root'
      }
    ]
  },
  {
    _id: 'dev-aaron',
    user: 'dev-aaron',
    db: 'admin',
    roles: [
      {
        db: 'admin',
        role: 'clusterMonitor'
      },
      {
        db: 'admin',
        role: 'custom-writeAnyDatabase-noDropCollOrIndex'
      },
      {
        db: 'admin',
        role: 'readAnyDatabase'
      }
    ]
  },
  {
    _id: 'custom-app-server',
    user: 'custom-app-server',
    db: 'admin',
    roles: [
      {
        db: 'admin',
        role: 'clusterMonitor'
      },
      {
        db: 'admin',
        role: 'custom-writeAnyDatabase-noDropCollOrIndex'
      },
      {
        db: 'admin',
        role: 'readAnyDatabase'
      }
    ]
  }
]
```

### Replica Set Mode, Writes, and Reads
* Replica set mode (AWS recommended) - presents all cluster instances automatically to drivers/clients
  * each cluster has a single replica set immutably named `rs0`
  * allows ability to specify `Read Concern`, `Write Concern`, and `Read Preference`
* Writes - Amazon DocumentDB ignores w=anything and is effectively w: 3 and j: true
  * atomic within a single document
* Reads - always durable, never dirty, 
  * reads from the primary instance are strongly consistent (except during a failover incident between write and read)
  * reads from replica instances are eventually consistent
  * read preferences (supported only in replica set mode) - can set per query or per driver
    * `primary` - route reads to cluster's primary instance for strong consistency. Fails during failover.
    * `primaryPreferred` - route reads to cluster's primary instance, but during failover, to a replica instance
    * `secondary` - read only from a replica instance. Fails if no replicas active.
    * `secondaryPreferred` - read from a replica instance, but if none are active, from the primary instance
    * `nearest` - uses lowest latency to any instance type

## MongoDB
* [Docs](https://www.mongodb.com/docs/v5.0) - version 5.0
* [MongoDB Shell](https://www.mongodb.com/docs/mongodb-shell/) (`mongosh`)
  * _"If you are using mongo shell, do not include the `retryWrites=false` command in any code string"_ ([source](https://docs.aws.amazon.com/documentdb/latest/developerguide/transactions.html))

### CRUD
```js
// delete one
db.conversations.remove({_id: ObjectId("6444b726893de0ee6d1b9880") })
```

### Data Model and Methods
* Transactions - 
  * always commit or abort a transactions (don't leave in incomplete state)
  * create the smallest transactions possible
* Indexes
  * single field index - 
  * compound index - 
  *  `db.collection.getIndexes()` - list indexes

### Schema Validation (not supported by DocumentDB - can use `ajv` and server logic instead for similar implementation)
* Validation occurs during inserts and updates
* Bypass with `bypassDocumentValidation` - user must have permission to execute the `bypassDocumentValidation` action
* Can use JSON Schema and/or Query Operators
* `validationLevel`
  * Newly inserted documents are always checked against their collection's validator
  * Existing documents are only validated when modified, with two options:
    * `strict` _(default)_ - an existing document being updated must be updated such that it is approved by the current validator
    * `moderate` - existing valid documents must stay valid when updated, but existing invalid documents may be updated and remain invalid
* `validationAction`
  * `error` _(default)_ - fail any insert or update that fails validation
  * `warn` - allow insert or update that fails validation, log the incident
```js
// view validator for a collection
db.getCollectionInfos({ name: "conversations" })
db.getCollectionInfos({ name: "conversations" })[0].options.validator
```

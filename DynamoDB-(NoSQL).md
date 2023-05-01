# Basics

### Keys and other attributes
* Partition Key (a.k.a. "Hash Key") - can be simple (`USER#${username}`) or composite (`USER#${username}#ORG${org_name}`, could have 3+ components as well)
* Sort Key - can also be simple or composite
* Composite vs. Simple Primary Key
  * Composite Primary Key has a Partition Key and a Sort Key
  * Simple Primary Key has only a Partition Key
* Indexing attributes vs. application attributes
  * Table modeling focuses on the indexing attributes (`PK`, `SK`, `GSI1PK`, `GSI1SK`, etc.) while other attributes make up the application attributes (`username`, `org`, etc.)

### Data types (to write)
* Strings, Booleans, Integers?, Floats?
* Lists
* Maps
* Sets

### Dates and UUIDs (DRAFT)
* ISO-8601 and epoch timestamps are sortable and thus work well in DynamoDB tables
  * example: <<>>
  * how to create in JavaScript: <<>>
* `TTL` attribute
  * DynamoDB can delete items programmatically using a `TTL` field containing an epoch timestamp 
  * Deletion occurs within 48 hours of that time, generally much faster
* KSUIDs
  * <<what they are>>
  * <<how to create in JavaScript>> 

# Expressions

### Read Expressions
* **Key Condition Expressions** - read only items matching key condition expression
  * ideal NoSQL use case, model data such that this is the regular use case
* Other expressions - non-ideal because read occurs with key condition expression, then the filter or projection expression occurs
  * **Filter expression** - read then filter on any attribute before returning
  * **Projection expression** - read then just return indicated attributes or nested properties of a list or map

### Write Expressions
* **Condition Expressions** - condition must be met to perform operation. Used for PutItem, UpdateItem, DeleteItem, and the batch and transactional equivalents
  * Condition examples: `attribute_exists()`, `attribute_not_exists()`, `begins_with()`, `contains()`, `size()`
  * prevents the need to fetch item and evaluate it before manipulating it
  * can operate on any attribute of an item, not just the keys
  * **Usage examples**
    * Preventing overwrites or checking for uniqueness
      * e.g. Use `attribute_not_exists()` on the primary key (very common for PutItems requests)
    * Limiting in-progress items (don't fully understand this example)
    * Verify permission to update a particular attribute on an item
      * e.g. Use `contains()` to check that an attribute of the item contains some value before updating another attribute
    * Verify an attribute of one item before updating an attribute of another item
      * e.g. Use `contains()` with `TransactWriteItem` with a `ConditionCheck` then `Delete`
* **Update Expressions**
  * `UpdateItem` instead of `PutItem` to update certain attributes instead of overwriting entire item
    * Attributes can be updated via `SET`, `REMOVE`, `ADD`, `DELETE`
  * **Usage examples**
    * Increment or decrement a value
      * e.g. `UpdateExpression="SET #views = #views + :inc"` (the read and write of `views` occur during one request)
    * Add nested property to a list or a map
      * e.g. `UpdateExpression="SET #phone.#mobile :cell"`
    * Adding or removing from a set
      * e.g. add a user to an admin set (sets produce idempotent results because they require member uniqueness)

# Modeling, Implementation

### Data Modeling 
* **(0) Understand your application**
* **(1) Create an entity-relationship diagram (ERD)**
  * rectangular boxes are entities, usually nouns, such as `User` or `Notes`
  * diamonds and lines are relationships such as one-to-one, one-to-many, and many-to-many
* **(2) Write out all of your access patterns**
  * Two common approaches: API-centric approach, UI-centric approach
  * Use a spreadsheet to list access patterns
* **(3) Model your primary key structure**
  * Often composite to enable access pattern of retrieving multiple entities or entity types
  * Use information that the client has at read time. A non-example is including a CreatedAt timestamp to ensure uniqueness - this is bad because the user can't know what timestamp to request
  * Use primary key prefixes to distinguish between entity types, e.g. `CUSTOMER#${CustomerId}` and `ORDER#${OrderId}`
* **(4) Satisfy additional access patterns with secondary indexes and streams**
  * Can overload secondary indexes (thus use generic keys like `GSI1PK`, `GSI1SK`)
  * <<>>

### Tips for implementation
* Keep separate indexing attributes and application attributes
  * e.g. indexing attribute - `PK = USER#${username}`, application attribute - `username = ${username}`
* Implement your data model at the very boundary of your application
  * <<>>
* Don't reuse indexing attributes across multiple indexes, even if they have the same value
  * e.g. for `SK = USER#alexdebrie` and `GSI1SK = USER#alexdebrie`, still keep `SK` and `GSI1SK` separate 
  * i.e. use `PK`, `SK`, `GSI1PK`, `GSI1SK`, `GSI2PK`, `GSI2PK`, etc.
* Add a business logic 'Type' attribute to every item's indexing attributes
  * e.g. `USER#${username}`
* Write scripts to help debug access patterns
  * Write CLI scripts that take parameters required for an access pattern and return the results
  * Write them when you implement your data model

### Key Questions for modeling
* Simple of composite primary key?
* What *interesting* requirements exist?
* Which entity to model first? 

# Strategies
### Strategies for one-to-many relationships
*How to fetch information about the parent entity when retrieving one or more of the child entities?*
* Denormalization by using a complex attribute
  * <<>>
* Denormalization by duplicating data
  * <<>>
* Composite primary key + the Query API action
  * Most common. 
* Secondary index + the Query API action
  * <<>>
* Composite sort keys with hierarchical data
  * <<>>

### Strategies for many-to-many relationships
* Shallow duplications - 
  * <<>>
* Adjacency list - 
  * <<>>
* Materialized graph - 
  * <<>>
* Normalization & multiple requests - 
  * <<>>

### Strategies for Filtering
* Filtering with the partition key
  * <<>>
* Filtering with the sort key
  * <<>>
* Composite sort key 
  * <<>>
* Sparse indexes
  * <<>>
* Filter expressions
  * <<>>
* Client-side filtering
  * <<>>

### Strategies for Sorting
* **Basics of sorting**
  * sorting happens only on the sort key and for scalar types - string, number, and binary. (not for maps, lists, or sets)
  * standardize sort keys to use only lowercase or uppercase letters (string and binary values are sorted lexicographically by [UTF-8 charset](https://www.charset.org/utf-8) bytes)
    * properly-capitalized values can then be stores in a separate attribute
  * sorting with timestamps - epoch or ISO-8601 are sortable and fine to use
  * sortable IDs - KSUID, [reference implementation](https://github.com/segmentio/ksuid) for Go, [Node.js implementation](https://github.com/novemberborn/ksuid)
* Sorting on changing attributes
  * <<>>
* Ascending vs. descending
  * <<>>
* Two relational access patterns in a single item collection
  * <<>>
* Zero-padding with numbers
  * enables lexicographic sorting when sorting with integers, e.g. sort on `SK` like `#READING#0000010` instead of `#READING#10`
* Faking ascending order
  * <<>>

### Strategies for Migrations
*"Migrations are intimidating at first, but they're entirely manageable. Once you've done one or two migrations, they will seem less scary." -Alex DeBrie*
* *Fundamental question* - is the migration *purely additive* or will one need to *edit existing items*? Purely additive is much easier, editing existing items probably requires running a batch job to scan items and decorate them with new attributes. 
* Adding new attributes to an existing entity 
  * <<>>
* Adding a new entity without relations
  * <<>>
* Adding a new entity type into an existing item collection
  * <<>>
* Joining existing items into a new item collection
  * <<>>
* Using parallel scans
  * <<>>

### Additional Strategies
* Ensuring uniqueness on two or more attributes
  * <<>>
* Handling sequential IDs
  * <<>>
* Pagination
  * <<>>
* Singleton items
  * <<>>
* Reference Counts
  * <<>>

# Resources for CHRT Tables

### chrtUserTradingData CLI Scripts for debugging access patterns
```py
def get_user(username):
<<>>
```
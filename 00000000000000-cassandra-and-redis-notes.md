Data model :
- Keyspace = > database
- A keyspace stores multiple column families
- Column family is similar to table,
-Column family has row id, and a column name - value collection
Map<row_id, map<column_name, value>>
-Each column family can have primary key(which is partition key(deciding on which node this will reside),
-And if the primary key is composite, the next column determine the clustering key(that decides which
- Columns will be stored together(first column then second and then third…) in the node where this column family is residing).This is why accessing specific columns is faster in Cassandra.
- Secondary indexes are also possible in cassandra(indexes on columns other than the members of PK)
- Secondary indexes are stored in a separate column family(and those are not replicated to the other nodes)
- Secondary indexes should be created on columns that don’t have high cardinality(possible unique values)
- Secondary indexes should be used cautiously as they exist on one node and the read request is sent to all nodes(from master node).This creates a performance penalty.Secondary indexes should also not be used when the column value updates frequently for a column which we want to index.
- Process of data modelling; (awesome video - https://www.youtube.com/watch?v=4D39wJu5Too)
- 1. find access patterns, 2. create denormalized tables for each access pattern, 3. bingo
- Cassandra also supports Counters (for counting likes, ratings etc) - counters are CRDT (Conflict-free Replicated Data Type)
- Cassandra also supports BATCH (multiple statements grouped together to ensure those are executed together). There are no ACID guarantees, but the batch execution results are eventually consistent.
***
- Storage components
- When a data is written, it first goes to commit log, then to mem tableand then to sstable
- Memtable - in memory hash table
- Commit log - exists in disk, when the node crashes, it helps in recovery(and building the memtable in memory again)
- Commit log is memmapped file and writes to the memory are flushed every 10 seconds to the commit log on disk
- Sstable - contains the data(Sorted String Table, using bloom filter etc)
- Each column family has a bloom filter associated with it to help with the primary key lookup
- Each row has a bloom filter associated with it to help with the column lookup within a row(i.e.whether a column has value in a row, or it is empty(empty columns are not written to the disk in cassandra)
- Rowcaches - row data(configurable) from the partition
- KeyCache - primary key to SSTable index mapping for quicker lookup in a column family


***
Redis:
- keys can be 5 mb long, key should be unique (your responsibility)
- keys can be assigned a TTL time
- Redis keys allow polymorphism, it can change anytime to any type (redis interprets the type)
- Redis is schema-less
- redis provides command for inc/dec integer values
- provides a lot of data structures like set, sorted set, hash
- provides geospatial types, where you can get the nearest neighbours based on lat/long coordinates
- provides transactions (group of commands are executed atomically and in isolation)
- redis also supports pubsub
- redis supports snapshots, you can take snapshots of the data

***
- Modern app talk: https://www.youtube.com/watch?v=fuT1Ryez_WU
(kafka, and cassandra)
- Four distributed system architectural patterns (https://www.youtube.com/watch?v=BO761Fj6HH8)
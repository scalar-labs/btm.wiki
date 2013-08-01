BTM XA datasources can be created via some java code or via a BTM-specific tool called the Resource Loader. You are free to choose the method you prefer, there is absolutely no difference between them.

### DataSource Properties ###

##### className #####
The name of the JDBC driver's ``XADataSource`` implementation class.

##### uniqueName #####
Each datasource must be assigned a unique name. This is required for distributed crash recovery.

##### minPoolSize #####
The minimum number of active connections the pool will try to keep in the pool.  In an idle system, the number of active connections will trend toward this value until it is reached.  Connections that are retired and bring the pool below this value will be replenished until this minimum pool size is reached.  Default value: 0.

##### maxPoolSize #####
The maximum number of active connections the pool will allow in the pool.  If this maximum is reached, a request for a connection from the pool will block the calling thread until a connection is available or the **acquisitionTimeout** is reached.  __This value should be overridden.__  Default value: 0.

##### maxIdleTime #####

##### maxLifeTime #####

##### acquireIncrement #####
This parameter controls how many connections are filled into the pool when the pool is empty but the **maxPoolSize** has not been reached.  If there aren't enough connections in the pool to fulfill a request, new connections will be created, by increments of **acquireIncrement** at a time.  Default value: 1.

##### acquisitionTimeout #####

##### acquisitionInterval #####

##### shareTransactionConnections #####

##### deferConnectionRelease #####

##### useTmJoin #####

##### automaticEnlistingEnabled #####

##### allowLocalTransactions #####

##### twoPcOrderingPosition #####

##### applyTransactionTimeout #####

##### ignoreRecoveryFailures #####

##### disabled #####


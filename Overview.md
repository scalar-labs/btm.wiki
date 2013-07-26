### Overview of the BTM JTA Transaction Manager ###
The Bitronix Transaction Manager (BTM) is a simple but complete implementation of the JTA 1.1 API. The goal is to provide a fully working XA transaction manager that provides all services required by the JTA API while trying to keep the code as simple as possible for easier understanding of the XA semantics. This is BTM's strongest point compared to its competitors: when something goes wrong it is much easier to figure out what to do thanks to the great care placed in useful error reporting and logging.

#### Pragmatic description ####
BTM is a perfect choice for a project using the Spring framework and willing to leverage [Spring's transactions capabilities](http://static.springsource.org/spring/docs/3.0.x/reference/transaction.html). You can safely mix JDBC and JMS accesses in a single unified transaction while you can use Spring's JDBC or JMS Templates with very good performance as BTM ships with efficient pools for both resource types.

It is also possible to integrate BTM in web containers like Tomcat or Jetty and get raw access to a JTA implementation to integrate for instance with Hibernate to get automatic session context management.

#### JDBC ####
For JDBC, the driver must provide an implementation of the [javax.sql.XADataSource](http://docs.oracle.com/javase/1.4.2/docs/api/javax/sql/XADataSource.html) interface. Please note that the underlying database must also provide some support to the driver one way or another. It is not possible to write a JDBC driver supporting XA for a database that does not support it. On the other hand, it is possible to write a driver that fakes XA support and this solution has been used by some vendors.

BTM also provides a way to allow any JDBC driver to take part in a XA transaction by emulating XA with the Last Resource Commit optimization. You can read more about this feature in the documentation.

A list of databases that have been tested with BTM is being maintained here.

#### JMS ####
For JMS, your vendor must provide an implementation of the [javax.jms.XAConnectionFactory](http://docs.oracle.com/javaee/1.4/api/javax/jms/XAConnectionFactory.html) interface. The same remark as for JDBC holds: only implementations truly supporting XA (or trying to) have been considered.

A list of JMS servers that have been tested with BTM is being maintained here.

#### JCA ####
JCA connectors could potentially be used too but BTM currently lacks support for them.
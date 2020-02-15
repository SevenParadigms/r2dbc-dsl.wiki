### Road map:

0) adding Reactive FlyWay throw `application.properties`

1) optimistic locking throw `application.properties` where value of some variable is the sync column name

2) dynamic interface generation throw schema with any format, also using `application.properties` and FormRepository implementation

3) enable on schema based model saving with automatic validation on all fields values by any schema and integration to Spring Security with ABAC Rules Policy 

4) PDF, DOC, HTML generation by query result in repository layer as ReportRepository implementation

5) enable heterogeneous queries and read balancing across clusters of different in type databases at the repository layer

6) enabling SQL algebra calculations for query execution at the cache layer
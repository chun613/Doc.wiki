# Scalability

## API

## Database 
Depending on the types of database, one or more scaling approaches are usually available. 

### Vertical scaling    
Increase capacity of database. For example, CPU, memory, storage (disk io), number of connections.
Scale up when you see cpu, memory, etc are reaching to 60-70% constantly.

### Read-only node   
A read-only node that syncs to the read-write node. 
Use this when your application is:
- read-heavy, like blogs
- reporting application 
- analytics application
- ... 

### Split node by business domain    
Split one database into muliple databases, each database is dedicated for different business domain. Similar to how we split services into micro-services by busines domain. 
Use this when:
- the database has almost reached it vertical scaling limit
- or, you want to mitigate the risk of issue in a single database affecting the entire system
- or, services are done by and operated by multiple teams independently  

### Database sharding 
Partition data into multiple nodes. 
Use this when:
- a single table or database reaches its limit
- or, you want to have certain level of fault tolerant by making copy of data

## Kubernetes

## Istio

## Middleware
### Redis
### Prometheus
### InfluxDB
###
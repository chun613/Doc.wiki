# Scalability

## API
- Single API gateway
- Multiple API gateways with a load balancer in front of it
- Multiple clusters of API gateways with load balancer and CDN in front of it
- GraphQL federation API?
- Throttle API -> lb1, lb2, lb3

## Database 
Depending on the types of database, one or more scaling approaches are usually available. 

### Vertical scaling    
Increase capacity of database. For example, CPU, memory, storage (disk io), number of connections.
Scale-up when you see CPU, memory, etc are reaching 60-70% constantly.

### Read-only node   
A read-only node that syncs to the read-write node. 
Use this when your application is:
- read-heavy, like blogs
- reporting application 
- analytics application
- ... 

### Split node by business domain    
Split one database into multiple databases, each database is dedicated to a different business domain. Similar to how we split services into micro-services by business domain. 
Use this when:
- the database has almost reached its vertical scaling limit
- or, you want to mitigate the risk of the issue in a single database affecting the entire system
- or, services are done by and operated by multiple teams independently  

### Database sharding 
Partition data into multiple nodes. 
Use this when:
- a single table or database reaches its limit
- or, you want to have a certain level of fault-tolerant by making a copy of data

## Kubernetes

## Istio

## Middleware
### Redis
### Prometheus
### InfluxDB

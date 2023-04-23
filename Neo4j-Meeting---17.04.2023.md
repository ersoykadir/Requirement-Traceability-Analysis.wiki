# Neo4j Meeting

## Details
 
 **Date:**
17/04/2023

 **Location:** 
  Zoom

 **Duration:** 11.00 - 12:30

## Agenda
1. Crash course on neo4j from Yusuf Erdem Nacar
   
## Discussion

- Where to keep neo4j server,
  - AWS has problems when neo4j and its Graph Data Science(GDS) plugin is used.
  - Digital Ocean is better, but free use is 2 months.

- Neo4j query language

- Nodes
  - match (yusuf:User) return yusuf as users
- Relation
  - Relation with no direction
    - match (yusuf:User)-[r:OWNED_BY]-() return yusuf, r
    - match (yusuf:User)-[r:OWNED_BY]-(c:CatalogBase) return yusuf, r
  - Match only relations direction from c to yusuf
    - match (yusuf:User)<-[r:OWNED_BY]-(c:CatalogBase) return yusuf, r
- Data 
  - create, creates even if a node with same name exists
    - create (n:test) set [[n.name](http://n.name/)](http://n.name) = “kadir” return n
  - merge, doesn’t create if exists
- Match
  - match (n:test), (k:test)
  - where n.name=’kadir’ and k.name=’ece’
  - create (n)-[t:knows]-(k)
  - return *

- Subquery
- ![Untitled (14)](https://user-images.githubusercontent.com/49765256/233842679-d7e65720-26fd-4b0a-b378-7f5e93904320.png)

- Nodes can be created with query like above or there is an option of creating from json or python class
- Multiple queries can be run with different sessions or single session different transactions


## Action Items 

| # | Details | Assignee(s) | Due | Issue |
|:-:|:---------:|:-----------:|:---:|-- |

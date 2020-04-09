# TYPES

## 1. Referenced/Normalized
## 2. Embed/Denormalized

# Referenced/Normalized

* Let's say we have movies and actors, this means a movie can have many actors so in this case, we will create two documents one for each and since the movie can have many actors we will embed only the id of the actor into the movie document, this is also called child referencing.

* Performance: it’s easier to query each document on its own

*We need 2 queries to get data from the referenced document

#  Embed/Denormalized

* In this case, we don't have to create two documents but rather one document which has many actors
* Performance: we can get all the information in one query
* Impossible to query the embedded document on its own

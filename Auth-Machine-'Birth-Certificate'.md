# Introduction
This machine answer the question :
> **Who** can **access what**, **access where** by **what device**?

# Specification
1. Framework : Lumen 5.2
2. Database : MongoDB
3. Auth : JWT

# COLLECTION SCHEME
### Table Clients
* Application
* Company
* Key
* Secret
* Grants
* * Scopes
* Expires
** Time
** Range

### Table Users
* Email
* Password
* Person
* Accesses
** Application
** Company
** Scopes
** Expire
*** Time
*** Range

# Grant
* Client Credential 
* Password
# Introduction
This machine answer the question :
> **Who** can **access what**, **access where** by **what device**?

# Specification
1. Framework : Lumen 5.2
2. Database : MongoDB
3. Auth : JWT

# Collection Schema
### Table Clients
* Application
* Company
* Key
* Secret
* Grants
   * Scopes
* Expire
   * Time
   * Range

### Table Users
* Email
* Password
* Person
* Accesses
  * Application
  * Company
  * Scopes
  * User
  * Expire

# Grant Type
1. Client Credential
2. Password
# Introduction
This machine answer the question :
> **Who** can **access what**, **access where** by **what device**?

# Specification
1. Framework : Lumen 5.2
2. Database : MongoDB
3. Auth : JWT

# COLLECTION SCHEME
### Table Clients
1.  Application
2. Company
3. Key
4. Secret
5. Grants
   * Scopes
6. Expires
   * Time
   * Range

### Table Users
1. Email
2. Password
3. Person
4. Accesses
* Application
* Company
* Scopes
* Expire

# Grant
* Client Credential 
* Password
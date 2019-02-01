# ClientDB.js

![](https://img.shields.io/npm/v/clientdb.js.svg?colorB=green&style=for-the-badge) 
![](https://img.shields.io/npm/l/clientdb.js.svg?colorB=blue&style=for-the-badge)

ClientDB.js is an interface for IndexedDB, provide reactive simple APIs, all requests return a promise.

_(IndexedDB is an in-browser database with slightly more advantages than other in-browser databases. For example more storage space, support more complex data structure. But its APIs are complex to use)_


## Features:

- ✅ Basic CRUD (create, read, update, delete) data records
- ✅ Filter data using keys/indices
- ✅ Reactive (subscribe event when insert, update, remove and removeAll)
- [TODO] Filter with paging, limit, relationship
### Client, Server and TimeGate
![architecture]
(https://raw.githubusercontent.com/mementoweb/timegate/master/doc/client_server.png)
![architecture]
(https://raw.githubusercontent.com/mementoweb/timegate/master/doc/client_server_tg.png)
![architecture]
(https://raw.githubusercontent.com/mementoweb/timegate/master/doc/sequence.png)

### Architecture
![architecture]
(https://raw.githubusercontent.com/mementoweb/timegate/master/doc/architecture.png)

The system can be seen as three components.

- The Memento user who wishes to retrieve an older version of a resource
- The entity where the active version (original URI) and revisions (mementos) can be accessed. This entity must provide a version access API.
- The TimeGate which itself is composed of two main elements:
  - One API-specific handler
  - The generic TimeGate code
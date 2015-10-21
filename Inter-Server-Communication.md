# Inter-Server Communication
Every communication between the servers is made over the pub/sub mechanism. 
The pub/sub mechanism is provided by the redis cache server. Therefore Redis is necessary to run an instance of AthenaMT.

There are multiple channels, which will be subscribed by the different servers.
- Account 

    Which is used to notify the account server about changes.

- World-Servername

    Which is used to notify the world server about changes, login attempts etc.

- Region-Servername

    Which is used by the world server to notify all region servers.

- Region-Servername-NodeID

    Which is used by the world server to notify a specific region server.

- Region-Servername-Mapname

    Which is used by the world server to notify the region server, which is responsible for the specific map.

More to come soon. 
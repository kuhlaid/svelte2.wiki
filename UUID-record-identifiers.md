Ensuring we have unique record identifiers on the client and server are important for pushing new client side records to the server to prevent ID collision when the client and server data merges.

UUID was added on the front-end for this app to provide a unique ID to records created by the users while not connecting to a network since simple auto-increment ID (integer) does not work in a PWA setting where the app is not always talking to the data server to get or push data. UUID version 1 was chosen for this project since it is timestamp based and an extra field can be included in the data to distinguish between server side generated data or client side if that is so desired.

The same UUID process was included in the server side API so both client and server are working with UUID.
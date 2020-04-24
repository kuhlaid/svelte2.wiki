When I say server side I mean data in the cloud or some external data source from this app (not data we save offline in the browser within indexedDb or localStorage). Maybe it is SQL Server, maybe it is MySQL, AWS, or CouchDb. Whatever you db flavor of choice, the data should be accessed from this app via an OAuth connection. This app will not attempt to build the API for you but it will attempt to handle OAuth2 tokens from a server side API. This approach makes this app more flexible to developers and will make it easier for others to work with this code for their own purposes.

When this PWA receives data from the API, the data array sent from the API should be side-loaded with the data configuration (how the edit form for a data record should be built). Each data record will have a reference to the configuration it is linked to. Each unique data form configuration will be stored in the PWA indexedDb database along with the data, but in separate tables.

An example of JSON data from the server that contains a few example records and the dynamic form generator configuration side-loaded:
```
{
   "api":{
      "config":{
         "id":"1",
         "name":"ProduceFormly",
         "version":"1.0",
         "description":"svelte2 PWA testing against Laravel data API with Svelte Formly dynamic form generator configuration",
         "fields":"[{\"type\":\"text\",\"name\":\"name\",\"label\":\"Produce name:\",\"value\":\"\",\"id\":\"name\",\"class\":[\"form-control\"],\"placeholder\":\"Enter name of produce\",\"validation\":[\"required\"],\"messages\":{\"required\":\"Produce name field is required!\"},\"description\":{\"class\":[\"custom-class-desc\"]}},{\"type\":\"text\",\"name\":\"price\",\"label\":\"Price:\",\"value\":\"\",\"id\":\"price\",\"class\":[\"form-control\"],\"placeholder\":\"Enter produce price\",\"validation\":[\"required\"],\"messages\":{\"required\":\"Price is required!\"},\"description\":{\"class\":[\"custom-class-desc\"]}},{\"type\":\"text\",\"name\":\"description\",\"label\":\"Produce description:\",\"value\":\"\",\"id\":\"name\",\"class\":[\"form-control\"],\"placeholder\":\"Enter produce description\",\"validation\":[\"required\"],\"messages\":{\"required\":\"Description field is required!\"},\"description\":{\"class\":[\"custom-class-desc\"]}}]"
      },
      "data":"[{\"uuid\":\"9065e639-1dc9-4e04-a9df-52cef0def13a\",\"name\": \"banana\",\"price\": \"$2.99\",\"description\": \"It is a purple banana!\",\"created\": \"1587617844320\",\"apiid\":\"1\"},{\"uuid\":\"9065e639-250a-4907-a174-6ba598ac2adb\",\"name\": \"apple\",\"price\": \"$0.99\",\"description\": \"Mac\",\"created\": \"1587617844321\",\"apiid\":\"1\"},{\"uuid\":\"9065e639-27b9-4701-9ea3-30e2726eedb7\",\"name\": \"kale\",\"price\": \"$0.01\",\"description\": \"Free\",\"created\": \"1587617844322\",\"apiid\":\"1\"}]"
   }
}
```


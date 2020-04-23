When I say server side I mean data in the cloud or some external data source from this app (not data we save offline in the browser within indexedDb or localStorage). Maybe it is SQL Server, maybe it is MySQL, AWS, or CouchDb. Whatever you db flavor of choice, the data should be accessed from this app via an OAuth connection. This app will not attempt to build the API for you but it will attempt to handle OAuth2 tokens from a server side API. This approach makes this app more flexible to developers and will make it easier for others to work with this code for their own purposes.

When this PWA receives data from the API, the data array sent from the API should be side-loaded with the data configuration (how the edit form for a data record should be built). Each data record will have a reference to the configuration it is linked to. Each unique data form configuration will be stored in the PWA indexedDb database along with the data, but in separate tables.

An example of JSON data from the server that contains a few example records and the dynamic form generator configuration side-loaded:
```
{
   "api":{
      "uuid":"9065e639-2b11-49b0-be36-19d92b9fc3c7",
      "name":"ProduceFormly",
      "version":"v0.1.6",
      "description":"svelte2 PWA testing against Laravel data API with Svelte Formly dynamic form generator configuration",
      "data":"[{\"uuid\":\"9065e639-1dc9-4e04-a9df-52cef0def13a\",\"name\": \"banana\",\"price\": \".99\",\"description\": \"It is a purple banana!\",\"created\": \"1587617844320\"},{\"uuid\":\"9065e639-250a-4907-a174-6ba598ac2adb\",\"name\": \"apple\",\"price\": \".99\",\"description\": \"Mac\",\"created\": \"1587617844321\"},{\"uuid\":\"9065e639-27b9-4701-9ea3-30e2726eedb7\",\"name\": \"kale\",\"price\": \".01\",\"description\": \"Free\",\"created\": \"1587617844322\"}]"
   },
   "data-dictionary":{
      "uuid":"9065e639-2e78-425f-a2d1-524e8b645023",
      "fields":"[{type: \"text\",name: \"name\",label: \"Produce name:\",value: \"\",id: \"name\",class: [\"form-control\"],placeholder: \"Enter name of produce\",validation: [\"required\"],messages: {required: \"Produce name field is required!\"},description: {class: [\"custom-class-desc\"]}},{type: \"text\",name: \"price\",label: \"Price:\",value: \"\",id: \"price\",class: [\"form-control\"],placeholder: \"Enter produce price\",validation: [\"required\"],messages: {required: \"Price is required!\"},description: {class: [\"custom-class-desc\"]}},{type: \"text\",name: \"description\",label: \"Produce description:\",value: \"\",id: \"name\",class: [\"form-control\"],placeholder: \"Enter produce description\",validation: [\"required\"],messages: {required: \"Description field is required!\"},description: {class: [\"custom-class-desc\"]}}]"
   }
}
```


The `Client` plugin is a wrapper over the [Telogical client micro service](https://github.com/Telogical/Clients).


|parameter|type|description|required|
|---------|----|-----------|--------|
|baseURL|string|the URL of the microservice|true|
|clientID|string|the Telogical assigned ID of the client|true|
|application|string|the application name|false|
|configuration|string|the application's configuration|false|

##### Usage Example

```js

var client = require('telq/plugins/client');
var q = require('telq'); 
q.use(client);

var baseURL = 'http://localhost';
var clientID = '12345';

var clientOptions = {
  'baseURL': baseURL,
  'clientID': clientID
};
var qClient = q.telogical.client(clientOptions);

qClient.then(doSomething, handleError);
```
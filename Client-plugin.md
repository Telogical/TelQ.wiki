The `Client` plugin is a wrapper over the [Telogical client micro service](https://github.com/Telogical/Clients).

##### Building Options

The `Client` plugin creates a `q.telogical.client` function that takes an `options` `Object` that takes these properties:

|property|type|description|required|
|---------|----|-----------|--------|
|baseURL|`String`|the URL of the microservice|true|
|clientID|`String`|the Telogical assigned ID of the client|true|
|application|`String`|the application name|false|
|configuration|`String`|the application's configuration|false|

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
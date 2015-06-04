### Welcome to the testlink-connect wiki!

`testlink-connect` is a node module that can be used to interact with testlinks xmlrpc api.
#### Downloading

To download from [npmjs.org](https://www.npmjs.com/package/testlink-connect) 

```npm i testlink-connect```

#### Getting Started

Require `testlink-connect` in your `.js` file.

    var TestlinkConnect = require("testlink-connect");

Initialize your your instance of `testlink-connect` into a variable. 

    var tc = new TestlinkConnect(<apiKey>, <url>);

You can find your api key, on the account settings page of your testlink. You can find it by going to your testlink url and adding '/lib/usermanagement/userInfo.php'. It will probably look like the image below.



You will need the xmlrpc url as well as your testlink API key.

`<testlink url>/lib/usermanagement/userInfo.php`
`<testlink url>/lib/api/xmlrpc/v1/xmlrpc.php`




[Method Descriptions](../Methods)
> Pinned source for NetBird v0.86.0: [netbirdio/docs@3a7e023c2db8a9c900028314ab001032821c3662:src/pages/ipa/resources/exit-nodes.mdx](https://github.com/netbirdio/docs/blob/3a7e023c2db8a9c900028314ab001032821c3662/src/pages/ipa/resources/exit-nodes.mdx)

## List all Exit Nodes   (GET /api/exit-nodes)

Returns a list of all exit nodes

**GET /api/exit-nodes Request**

**cURL**

```bash
curl -X GET https://api.netbird.io/api/exit-nodes \
-H 'Accept: application/json' \
-H 'Authorization: Token <TOKEN>' 
```

```js
const axios = require('axios');

let config = {
  method: 'get',
  maxBodyLength: Infinity,
  url: '/api/exit-nodes',
  headers: {     
    'Accept': 'application/json',    
    'Authorization': 'Token <TOKEN>'
  }  
};

axios(config)
.then((response) => {
  console.log(JSON.stringify(response.data));
})
.catch((error) => {
  console.log(error);
});
```

```python
import requests
import json

url = "https://api.netbird.io/api/exit-nodes"

headers = {     
  'Accept': 'application/json',
  'Authorization': 'Token <TOKEN>'
}

response = requests.request("GET", url, headers=headers)

print(response.text)
```

```go
package main

import (
  "fmt"
  "strings"
  "net/http"
  "io/ioutil"
)

func main() {

  url := "https://api.netbird.io/api/exit-nodes"
  method := "GET"
  
  client := &http.Client {
  }
  req, err := http.NewRequest(method, url, nil)

  if err != nil {
    fmt.Println(err)
    return
  }
  
    
  req.Header.Add("Accept", "application/json")
  req.Header.Add("Authorization", "Token <TOKEN>")

  res, err := client.Do(req)
  if err != nil {
    fmt.Println(err)
    return
  }
  defer res.Body.Close()

  body, err := ioutil.ReadAll(res.Body)
  if err != nil {
    fmt.Println(err)
    return
  }
  fmt.Println(string(body))
}
```

```ruby
require "uri"
require "json"
require "net/http"

url = URI("https://api.netbird.io/api/exit-nodes")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Get.new(url)
request["Accept"] = "application/json"
request["Authorization"] = "Token <TOKEN>"

response = https.request(request)
puts response.read_body
```

```java
OkHttpClient client = new OkHttpClient().newBuilder()
  .build();

Request request = new Request.Builder()
  .url("https://api.netbird.io/api/exit-nodes")
  .method("GET")    
  .addHeader("Accept", "application/json")
  .addHeader("Authorization: Token <TOKEN>")
  .build();
Response response = client.newCall(request).execute();
```

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api.netbird.io/api/exit-nodes',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'GET',  
  CURLOPT_HTTPHEADER => array(        
    'Accept: application/json',
    'Authorization: Token <TOKEN>'
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```

**Response**

**Example**

```json
[
  {
    "id": "chacdk86lnnboviihd7g",
    "name": "EU Egress",
    "description": "Internet egress for EU teams",
    "enabled": true,
    "auto_apply": true,
    "peers": [
      {
        "peer_id": "chacbco6lnnbn6cg5s91",
        "metric": 100,
        "enabled": true
      }
    ]
  }
]
```

**Schema**

```json
[
  {
    "id": "string",
    "name": "string",
    "description": "string",
    "enabled": "boolean",
    "auto_apply": "boolean",
    "peers": [
      {
        "peer_id": "string",
        "metric": "integer",
        "enabled": "boolean"
      }
    ]
  }
]
```

***

## Create an Exit Node   (POST /api/exit-nodes)

Creates an exit node

### Request-Body Parameters

**name (type: string; required; minLen: 1; maxLen: 40)**

Exit node name, shown to users in the NetBird client

**description (type: string; optional)**

Exit node description

**enabled (type: boolean; required)**

Exit node status. A disabled exit node is not distributed to any peer

**auto\_apply (type: boolean; optional)**

Select this exit node automatically on the peers that its access control policies allow. When false, users select it in the client. Defaults to true when omitted

**peers (type: object\[]; required)**

**Peers that route internet traffic for this exit node. More than one enabled peer enables high availability**

**peer\_id (type: string; required)**

ID of a peer that routes internet traffic for this exit node

**metric (type: integer; required; min: 1; max: 9999)**

Peer priority within the exit node. The enabled peer with the lowest metric is the primary, the others take over when it is unavailable

**enabled (type: boolean; required)**

Whether this peer routes traffic for the exit node

**POST /api/exit-nodes Request**

**cURL**

```bash
curl -X POST https://api.netbird.io/api/exit-nodes \
-H 'Accept: application/json' \
-H 'Content-Type: application/json' \
-H 'Authorization: Token <TOKEN>' \
--data-raw '{
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
}'
```

```js
const axios = require('axios');
let data = JSON.stringify({
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
});
let config = {
  method: 'post',
  maxBodyLength: Infinity,
  url: '/api/exit-nodes',
  headers: {     
    'Accept': 'application/json',    
    'Content-Type': 'application/json',
    'Authorization': 'Token <TOKEN>'
  },  
  data : data
};

axios(config)
.then((response) => {
  console.log(JSON.stringify(response.data));
})
.catch((error) => {
  console.log(error);
});
```

```python
import requests
import json

url = "https://api.netbird.io/api/exit-nodes"
payload = json.dumps({
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
})
headers = {   
  'Content-Type': 'application/json',  
  'Accept': 'application/json',
  'Authorization': 'Token <TOKEN>'
}

response = requests.request("POST", url, headers=headers, data=payload)

print(response.text)
```

```go
package main

import (
  "fmt"
  "strings"
  "net/http"
  "io/ioutil"
)

func main() {

  url := "https://api.netbird.io/api/exit-nodes"
  method := "POST"
  
  payload := strings.NewReader(`{
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
}`)
  client := &http.Client {
  }
  req, err := http.NewRequest(method, url, payload)

  if err != nil {
    fmt.Println(err)
    return
  }
  
  
  req.Header.Add("Content-Type", "application/json")  
  req.Header.Add("Accept", "application/json")
  req.Header.Add("Authorization", "Token <TOKEN>")

  res, err := client.Do(req)
  if err != nil {
    fmt.Println(err)
    return
  }
  defer res.Body.Close()

  body, err := ioutil.ReadAll(res.Body)
  if err != nil {
    fmt.Println(err)
    return
  }
  fmt.Println(string(body))
}
```

```ruby
require "uri"
require "json"
require "net/http"

url = URI("https://api.netbird.io/api/exit-nodes")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Post.new(url)
request["Content-Type"] = "application/json"
request["Accept"] = "application/json"
request["Authorization"] = "Token <TOKEN>"

request.body = JSON.dump({
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
})
response = https.request(request)
puts response.read_body
```

```java
OkHttpClient client = new OkHttpClient().newBuilder()
  .build();
MediaType mediaType = MediaType.parse("application/json");
RequestBody body = RequestBody.create(mediaType, '{
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
}');
Request request = new Request.Builder()
  .url("https://api.netbird.io/api/exit-nodes")
  .method("POST", body)  
  .addHeader("Content-Type", "application/json")  
  .addHeader("Accept", "application/json")
  .addHeader("Authorization: Token <TOKEN>")
  .build();
Response response = client.newCall(request).execute();
```

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api.netbird.io/api/exit-nodes',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',  
  CURLOPT_POSTFIELDS => '{
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
}',
  CURLOPT_HTTPHEADER => array(    
    'Content-Type: application/json',    
    'Accept: application/json',
    'Authorization: Token <TOKEN>'
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```

**Response**

**Example**

```json
{
  "id": "chacdk86lnnboviihd7g",
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
}
```

**Schema**

```json
{
  "id": "string",
  "name": "string",
  "description": "string",
  "enabled": "boolean",
  "auto_apply": "boolean",
  "peers": [
    {
      "peer_id": "string",
      "metric": "integer",
      "enabled": "boolean"
    }
  ]
}
```

***

## Retrieve an Exit Node   (GET /api/exit-nodes/{exitNodeId})

Get information about an exit node

### Path Parameters

**exitNodeId (type: string; required)**

The unique identifier of an exit node

**GET /api/exit-nodes/{exitNodeId} Request**

**cURL**

```bash
curl -X GET https://api.netbird.io/api/exit-nodes/{exitNodeId} \
-H 'Accept: application/json' \
-H 'Authorization: Token <TOKEN>' 
```

```js
const axios = require('axios');

let config = {
  method: 'get',
  maxBodyLength: Infinity,
  url: '/api/exit-nodes/{exitNodeId}',
  headers: {     
    'Accept': 'application/json',    
    'Authorization': 'Token <TOKEN>'
  }  
};

axios(config)
.then((response) => {
  console.log(JSON.stringify(response.data));
})
.catch((error) => {
  console.log(error);
});
```

```python
import requests
import json

url = "https://api.netbird.io/api/exit-nodes/{exitNodeId}"

headers = {     
  'Accept': 'application/json',
  'Authorization': 'Token <TOKEN>'
}

response = requests.request("GET", url, headers=headers)

print(response.text)
```

```go
package main

import (
  "fmt"
  "strings"
  "net/http"
  "io/ioutil"
)

func main() {

  url := "https://api.netbird.io/api/exit-nodes/{exitNodeId}"
  method := "GET"
  
  client := &http.Client {
  }
  req, err := http.NewRequest(method, url, nil)

  if err != nil {
    fmt.Println(err)
    return
  }
  
    
  req.Header.Add("Accept", "application/json")
  req.Header.Add("Authorization", "Token <TOKEN>")

  res, err := client.Do(req)
  if err != nil {
    fmt.Println(err)
    return
  }
  defer res.Body.Close()

  body, err := ioutil.ReadAll(res.Body)
  if err != nil {
    fmt.Println(err)
    return
  }
  fmt.Println(string(body))
}
```

```ruby
require "uri"
require "json"
require "net/http"

url = URI("https://api.netbird.io/api/exit-nodes/{exitNodeId}")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Get.new(url)
request["Accept"] = "application/json"
request["Authorization"] = "Token <TOKEN>"

response = https.request(request)
puts response.read_body
```

```java
OkHttpClient client = new OkHttpClient().newBuilder()
  .build();

Request request = new Request.Builder()
  .url("https://api.netbird.io/api/exit-nodes/{exitNodeId}")
  .method("GET")    
  .addHeader("Accept", "application/json")
  .addHeader("Authorization: Token <TOKEN>")
  .build();
Response response = client.newCall(request).execute();
```

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api.netbird.io/api/exit-nodes/{exitNodeId}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'GET',  
  CURLOPT_HTTPHEADER => array(        
    'Accept: application/json',
    'Authorization: Token <TOKEN>'
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```

**Response**

**Example**

```json
{
  "id": "chacdk86lnnboviihd7g",
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
}
```

**Schema**

```json
{
  "id": "string",
  "name": "string",
  "description": "string",
  "enabled": "boolean",
  "auto_apply": "boolean",
  "peers": [
    {
      "peer_id": "string",
      "metric": "integer",
      "enabled": "boolean"
    }
  ]
}
```

***

## Update an Exit Node   (PUT /api/exit-nodes/{exitNodeId})

Update/Replace an exit node, including its peers

### Path Parameters

**exitNodeId (type: string; required)**

The unique identifier of an exit node

### Request-Body Parameters

**name (type: string; required; minLen: 1; maxLen: 40)**

Exit node name, shown to users in the NetBird client

**description (type: string; optional)**

Exit node description

**enabled (type: boolean; required)**

Exit node status. A disabled exit node is not distributed to any peer

**auto\_apply (type: boolean; optional)**

Select this exit node automatically on the peers that its access control policies allow. When false, users select it in the client. Defaults to true when omitted

**peers (type: object\[]; required)**

**Peers that route internet traffic for this exit node. More than one enabled peer enables high availability**

**peer\_id (type: string; required)**

ID of a peer that routes internet traffic for this exit node

**metric (type: integer; required; min: 1; max: 9999)**

Peer priority within the exit node. The enabled peer with the lowest metric is the primary, the others take over when it is unavailable

**enabled (type: boolean; required)**

Whether this peer routes traffic for the exit node

**PUT /api/exit-nodes/{exitNodeId} Request**

**cURL**

```bash
curl -X PUT https://api.netbird.io/api/exit-nodes/{exitNodeId} \
-H 'Accept: application/json' \
-H 'Content-Type: application/json' \
-H 'Authorization: Token <TOKEN>' \
--data-raw '{
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
}'
```

```js
const axios = require('axios');
let data = JSON.stringify({
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
});
let config = {
  method: 'put',
  maxBodyLength: Infinity,
  url: '/api/exit-nodes/{exitNodeId}',
  headers: {     
    'Accept': 'application/json',    
    'Content-Type': 'application/json',
    'Authorization': 'Token <TOKEN>'
  },  
  data : data
};

axios(config)
.then((response) => {
  console.log(JSON.stringify(response.data));
})
.catch((error) => {
  console.log(error);
});
```

```python
import requests
import json

url = "https://api.netbird.io/api/exit-nodes/{exitNodeId}"
payload = json.dumps({
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
})
headers = {   
  'Content-Type': 'application/json',  
  'Accept': 'application/json',
  'Authorization': 'Token <TOKEN>'
}

response = requests.request("PUT", url, headers=headers, data=payload)

print(response.text)
```

```go
package main

import (
  "fmt"
  "strings"
  "net/http"
  "io/ioutil"
)

func main() {

  url := "https://api.netbird.io/api/exit-nodes/{exitNodeId}"
  method := "PUT"
  
  payload := strings.NewReader(`{
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
}`)
  client := &http.Client {
  }
  req, err := http.NewRequest(method, url, payload)

  if err != nil {
    fmt.Println(err)
    return
  }
  
  
  req.Header.Add("Content-Type", "application/json")  
  req.Header.Add("Accept", "application/json")
  req.Header.Add("Authorization", "Token <TOKEN>")

  res, err := client.Do(req)
  if err != nil {
    fmt.Println(err)
    return
  }
  defer res.Body.Close()

  body, err := ioutil.ReadAll(res.Body)
  if err != nil {
    fmt.Println(err)
    return
  }
  fmt.Println(string(body))
}
```

```ruby
require "uri"
require "json"
require "net/http"

url = URI("https://api.netbird.io/api/exit-nodes/{exitNodeId}")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Put.new(url)
request["Content-Type"] = "application/json"
request["Accept"] = "application/json"
request["Authorization"] = "Token <TOKEN>"

request.body = JSON.dump({
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
})
response = https.request(request)
puts response.read_body
```

```java
OkHttpClient client = new OkHttpClient().newBuilder()
  .build();
MediaType mediaType = MediaType.parse("application/json");
RequestBody body = RequestBody.create(mediaType, '{
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
}');
Request request = new Request.Builder()
  .url("https://api.netbird.io/api/exit-nodes/{exitNodeId}")
  .method("PUT", body)  
  .addHeader("Content-Type", "application/json")  
  .addHeader("Accept", "application/json")
  .addHeader("Authorization: Token <TOKEN>")
  .build();
Response response = client.newCall(request).execute();
```

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api.netbird.io/api/exit-nodes/{exitNodeId}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'PUT',  
  CURLOPT_POSTFIELDS => '{
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
}',
  CURLOPT_HTTPHEADER => array(    
    'Content-Type: application/json',    
    'Accept: application/json',
    'Authorization: Token <TOKEN>'
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```

**Response**

**Example**

```json
{
  "id": "chacdk86lnnboviihd7g",
  "name": "EU Egress",
  "description": "Internet egress for EU teams",
  "enabled": true,
  "auto_apply": true,
  "peers": [
    {
      "peer_id": "chacbco6lnnbn6cg5s91",
      "metric": 100,
      "enabled": true
    }
  ]
}
```

**Schema**

```json
{
  "id": "string",
  "name": "string",
  "description": "string",
  "enabled": "boolean",
  "auto_apply": "boolean",
  "peers": [
    {
      "peer_id": "string",
      "metric": "integer",
      "enabled": "boolean"
    }
  ]
}
```

***

## Delete an Exit Node and its policies   (DELETE /api/exit-nodes/{exitNodeId})

Delete an exit node and the access control policies whose destination it is

### Path Parameters

**exitNodeId (type: string; required)**

The unique identifier of an exit node

**DELETE /api/exit-nodes/{exitNodeId} Request**

**cURL**

```bash
curl -X DELETE https://api.netbird.io/api/exit-nodes/{exitNodeId} \
-H 'Authorization: Token <TOKEN>' 
```

```js
const axios = require('axios');

let config = {
  method: 'delete',
  maxBodyLength: Infinity,
  url: '/api/exit-nodes/{exitNodeId}',
  headers: {         
    'Authorization': 'Token <TOKEN>'
  }  
};

axios(config)
.then((response) => {
  console.log(JSON.stringify(response.data));
})
.catch((error) => {
  console.log(error);
});
```

```python
import requests
import json

url = "https://api.netbird.io/api/exit-nodes/{exitNodeId}"

headers = {     
  'Authorization': 'Token <TOKEN>'
}

response = requests.request("DELETE", url, headers=headers)

print(response.text)
```

```go
package main

import (
  "fmt"
  "strings"
  "net/http"
  "io/ioutil"
)

func main() {

  url := "https://api.netbird.io/api/exit-nodes/{exitNodeId}"
  method := "DELETE"
  
  client := &http.Client {
  }
  req, err := http.NewRequest(method, url, nil)

  if err != nil {
    fmt.Println(err)
    return
  }
  
    
  req.Header.Add("Authorization", "Token <TOKEN>")

  res, err := client.Do(req)
  if err != nil {
    fmt.Println(err)
    return
  }
  defer res.Body.Close()

  body, err := ioutil.ReadAll(res.Body)
  if err != nil {
    fmt.Println(err)
    return
  }
  fmt.Println(string(body))
}
```

```ruby
require "uri"
require "json"
require "net/http"

url = URI("https://api.netbird.io/api/exit-nodes/{exitNodeId}")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Delete.new(url)
request["Authorization"] = "Token <TOKEN>"

response = https.request(request)
puts response.read_body
```

```java
OkHttpClient client = new OkHttpClient().newBuilder()
  .build();

Request request = new Request.Builder()
  .url("https://api.netbird.io/api/exit-nodes/{exitNodeId}")
  .method("DELETE")    
  .addHeader("Authorization: Token <TOKEN>")
  .build();
Response response = client.newCall(request).execute();
```

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api.netbird.io/api/exit-nodes/{exitNodeId}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'DELETE',  
  CURLOPT_HTTPHEADER => array(        
    'Authorization: Token <TOKEN>'
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```

***

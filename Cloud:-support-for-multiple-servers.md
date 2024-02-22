## Device with cloud support

When provisioning to an OCF Cloud is started the URI of the OCF cloud is taken from the `cis` property of the Cloud Configuration resource. (The identity of the OCF Cloud is stored in the `sid` property of the resource). Previously, it was possible only to store a single (URI, id) pair in the device. A situation might occur when the primary cloud server is down, the device will detect the loss of the cloud connection and will attempt to reconnect in periodic intervals. But a backup cloud server is available, we would like the device to attempt to connect there if the primary server is down.
For this case a support for setting multiple cloud servers and selecting between them was added. 

### Cloud configuration resource

The resource was extended by the `x.org.iotivity.servers`, which is a list of available cloud servers. Each item in this list a pair of an URI and an ID. The URIs must be unique, the IDs might not be. 

Extended for Cloud Configuration resource with two servers in JSON representation (retrievable by a GET request):
```json
{
  ...

  "cis": "coap+tcp://127.0.0.1:5683",
  "sid": "00000000-0000-0000-0000-000000000001",
  "x.org.iotivity.servers": [
    {
      "uri": "coap+tcp://127.0.0.1:5683",
      "id": "00000000-0000-0000-0000-000000000001"
    },
    {
      "uri": "coap+tcp://mock.cloud:5683",
      "id": "01020304-0506-0708-090a-0b0c0e0f1000"
    }
  ]

  ...
}
```

We see that all available cloud servers are listed in the `x.org.iotivity.servers` property. To determine which of the servers is currently selected examine the `cis` and `sid` properties. The `cis` property contains the URI of the selected server and the `sid` property contains the ID of the selected server.

As a minor optimization, when your device contains only a single available server the `x.org.iotivity.servers` property is not returned when the resource is queried by a GET request. But the `cis` and `sid` properties are returned and contains the values from the selected server. This ensures backwards compatibility of devices with a single available cloud server.

### Modifying cloud servers by C API

New C API to modify the cloud servers is available in the [oc_cloud.h](https://iotivity.org/iotivity-lite-doxygen/oc__cloud_8h.html) public header.

* `oc_cloud_add_server` - to add a server to the list of available cloud servers
* `oc_cloud_remove_server` - to remove a server from the list
* `oc_cloud_select_server` - to select a server from the list
* `oc_cloud_selected_server` - to return the selected server
* `oc_cloud_iterate_servers` - to iterate over the list

#### oc_cloud_provision_conf_resource

Calling `oc_cloud_provision_conf_resource` with valid parameters will update the Cloud Resource configuration and this update will also change the list of available cloud servers. The original list of servers will be replaced with a list containing a single server, whose properties will be set to values of the parameters provided to the function call.


### Modifying cloud servers by a POST request

TODO

### Persistence

### Redirect

TODO

### Retry

TODO
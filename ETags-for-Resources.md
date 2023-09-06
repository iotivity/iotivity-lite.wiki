Version: 2.2.5.7

ETags (Entity Tags) in CoAP (Constrained Application Protocol) are used to uniquely identify different versions of a resource. They play a crucial role in resource caching and efficient communication between CoAP clients and servers.

An ETag is an opaque string that represents the state or version of a resource on the server. Each time a resource changes, its ETag value is updated to reflect the new state. ETags are used by CoAP clients to determine whether a resource has been modified since their last request. ETags help in efficient resource updates. Instead of sending the entire resource with every request, the server can use ETags to determine whether the client's cached version is still valid. If it is, the server can respond with a minimal message, saving both time and bandwidth.

## Enabling ETag with CMake

To enable the compilation of the entire ETag feature when building with CMake, use the `OC_ETAG_ENABLED` switch. By default, it is turned off. To enable it, add `-DOC_ETAG_ENABLED=ON` to your CMake invocation.

```sh
mkdir build && cd build
cmake .. -DOC_ETAG_ENABLED=ON
```

## Enabling ETag with Make

To enable the compilation of the entire ETag feature when building with make, use the `ETAG` switch. By default, it is turned off. To enable it, add `ETAG=1` to your make invocation or environment.

```sh
cd port/linux
make ETAG=1
```

## Resource ETag

TODO

### GET request

TODO

### BATCH request

TODO

### Observing a resource

TODO

### Batch observing a resource

TODO


- updates by POST/PUT automatically update resources ETag and send notifications
- after API update of a resource use `oc_notify_resource_changed` to update ETag and notify observers
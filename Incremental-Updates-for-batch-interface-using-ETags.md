WORK-IN-PROGRESS



## Discovery resource

When querying the discovery resource with the batch interface the response can be very large, because it contains the payloads of selected discoverable and accessible resources. We can use the ETag CoAP option to avoid sending the payload again if we request it previously and no changes occurred when we request it again. However, once at least one relevant resource was updated, created or delete, the previous ETag is no longer valid and we will receive the full payload again. This corresponds to the specification in RFC 7252.

### Incremental Updates

We extend the ETag functionality to avoid sending the full payload if possible. We can utilize the properties of the IoTivity ETag implementation, namely:

* all resource ETags are unique
* ETags are strictly increasing (the later a resource has been created or updated the higher etag it will have)
* on device reset the ETags are regenerated (so the ordering of resource ETags might have changed)

So if the device has not been reset then we can use a previous ETag value to find which resources have been changed since that ETag was generated. (All resources that have an ETag with value higher than the previous ETag have been updated or created). So we can devise the following algorithm:

* Device receive a list of ETags
* Iterate all the receive ETags and find the maximum ETag value for which a resource exists in the device
  * If at least one such ETag exists in the list then we know that the device has not been reset
* When generating a batch response payload, skip the payload of resources that have an ETag value that is equal or lower than the maximum ETag. The user has received the content of those resources previously and the contents are still valid.


## See also:
(ETags for Resources)[https://github.com/iotivity/iotivity-lite/wiki/ETags-for-Resources]

## TODO:
* Incremental updates for collections
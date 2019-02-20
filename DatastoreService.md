`DatastoreService` is the main service used by the library. This service should be extended by your own datastore service which will be configured to your needs.

```js
constructor(public http: HttpClient) { }
```

### Properties

* `networkConfig`: `NetworkConfig` - global network configuration, see default values [here](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/network-config.interface.ts)

### Methods

#### buildUrl
```js
public buildUrl(model?: HalModel): string;
```
* returns URL composed of `baseUrl`, `endpoint`, and `model endpoint` (if model is passed)

### Additional info

`DatastoreService` can be configured via [`DatastoreConfig`](TBD link to the page) decorator.

_Note: Be aware that the values set in the `DatastoreService` constructor will be overriden by the values from the decorator if provided there._
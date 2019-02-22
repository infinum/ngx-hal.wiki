`DatastoreService` is the main service used by the library. This service should be extended by your own datastore service which will be configured to your needs.

```js
constructor(public http: HttpClient) { }
```

### Properties

* `networkConfig`: `NetworkConfig`
  * global network configuration
  * default values [here](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/network-config.interface.ts)
  * can be set via [`DatastoreConfig`](DatastoreConfig) decorator or by setting `networkConfig` direcly on `DatastoreService`

### Methods

#### buildUrl
```js
buildUrl(model?: HalModel): string;
```
* returns URL composed of `baseUrl`, `endpoint`, and `model endpoint` (if model is passed)

#### createHalDocument

```js
createHalDocument<T extends HalModel>(response: HttpResponse<T>, modelClass: ModelConstructor<T>): HalDocument<T>;
```

* returns an instance of `HalDocument` class or an instance of a class provided as a substitute for `HalDocument` class
* `HalDocument` class resolution strategy:
  * use `halDocumentClass` provided on a `ModelService` level (via [`ModelServiceConfig`](ModelServiceConfig))
  * if not provided on a `ModelService` level, use `halDocumentClass` provided on a `DatastoreService` level (via [`DatastoreConfig`](DatastoreConfig))
  * if not provided on a `DatastoreService` level, use a [default `HalDocument` class](HalDocument)

### Additional info

`DatastoreService` can be configured via [`DatastoreConfig`](DatastoreConfig) decorator.

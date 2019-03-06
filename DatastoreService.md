`DatastoreService` is the main service used by the library. This service should be extended by your own datastore service which will be configured to your needs.

```js
constructor(public http: HttpClient) { }
```

### Properties

* `networkConfig`: `NetworkConfig`
  * global network configuration
  * default values [here](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/network-config.interface.ts)
  * can be set via [`DatastoreConfig`](DatastoreConfig) decorator or by setting `networkConfig` direcly on `DatastoreService`

* `storage`: `HalStorage`

  * see [HalStorage](HalStorage)


### Methods

#### buildUrl
```js
buildUrl(model?: HalModel): string;
```
* returns URL composed of `baseUrl`, `endpoint`, and `model endpoint` (if model is passed)

#### createHalDocument

```js
createHalDocument<T extends HalModel>(rawResource: RawHalResource, modelClass: ModelConstructor<T>): HalDocument<T>;
```

* returns an instance of `HalDocument` class or an instance of a class provided as a substitute for `HalDocument` class
* `HalDocument` class resolution strategy:
  * use `halDocumentClass` provided on a `ModelService` level (via [`ModelServiceConfig`](ModelServiceConfig))
  * if not provided on a `ModelService` level, use `halDocumentClass` provided on a `DatastoreService` level (via [`DatastoreConfig`](DatastoreConfig))
  * if not provided on a `DatastoreService` level, use a [default `HalDocument` class](HalDocument)

#### findOne

```js
findOne<T extends HalModel>(
  modelClass: ModelConstructor<T>,
  modelId: string,
  includeRelationships: Array<string> = [],
  requestOptions: RequestOptions = {}
): Observable<T> {
```

* `modelClass`
  * class of a model which will be fetched

* `includeRelationships`: `Array<string>`
  * see [Fetching relationships](FetchingRelationships)

* `requestOptions`: `RequestOptions`
  * optional
  * additional request options

#### find

```js
find<T extends HalModel>(modelClass: ModelConstructor<T>, params: object): Observable<Array<T>>;
```

```js
find<T extends HalModel>(modelClass: ModelConstructor<T>, params: object, includeMeta: false): Observable<Array<T>>;
```

```js
find<T extends HalModel>(modelClass: ModelConstructor<T>, params: object, includeMeta: false, includeRelationships: Array<string>): Observable<Array<T>>;
```

```js
find<T extends HalModel>(modelClass: ModelConstructor<T>, params: object, includeMeta: true, includeRelationships: Array<string>, requestOptions: RequestOptions): Observable<HalDocument<T>>;
```

```js
find<T extends HalModel>(modelClass: ModelConstructor<T>, params: object, includeMeta: boolean, includeRelationships: Array<string>, requestOptions: RequestOptions ): Observable<HalDocument<T> | Array<T>>;
```
* `modelClass`
  * class of the models which are being fetched

* `params`: `object`
  * optional
  * parameters which will be send in the reqest

* `includeMeta`: `boolean`
  * optional
  * if omitted or `falsy`, `Observable<Array<Model>>` is returned
  * if `truthy`, `Observable<HalDocument<Model>>` is returned (see [HalDocument](HalDocument))

* `includeRelationships`: `Array<string>`
  * see [Fetching relationships](FetchingRelationships)

* `requestOptions`: `RequestOptions`
  * optional
  * additional request options


### Additional info

`DatastoreService` can be configured via [`DatastoreConfig`](DatastoreConfig) decorator.

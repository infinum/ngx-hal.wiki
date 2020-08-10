Your resource services must extend abstract `ModelService` class. `ModelService` gives a communication interface for HTTP requests.

```js
constructor(protected datastore: DatastoreService, private modelClass: {new(...args): Model });
```

### Methods

#### findOne

```js
findOne(modelId: string, includeRelationships: Array<string | RelationshipRequestDescriptor>, requestOptions: RequestOptions = {}, subsequentRequestsOptions: RequestOptions): Observable<Model>
```

* `modelId`: `string`

* `includeRelationships`
  * see [Fetching relationships](FetchingRelationships)

* `requestOptions`: `RequestOptions`
  * optional
  * additional request options
  * those options will be used only for the main request, custom options for relationship calls can be set via `subsequentRequestsOptions`

* `subsequentRequestsOptions`: `RequestOptions`
  * optional
  * when specified, the specified request options will be used for the relationship calls which do not have request options specified through `includeRelationships` parameter
  * if the specific relationship has request options specified in `includeRelationships`, `subsequentRequestsOptions` will be ignored for that API call

#### find

```js
find(params: object | { [param: string]: string | string[] } | HttpParams): Observable<Array<Model>>;
```
```js
find(params: object | { [param: string]: string | string[] } | HttpParams, includeMeta: false): Observable<Array<Model>>;
```

```js
find(params: object | { [param: string]: string | string[] } | HttpParams, includeMeta: true): Observable<HalDocument<Model>>;
```

```js
find(params: object | { [param: string]: string | string[] } | HttpParams, includeMeta: boolean, includeRelationships: Array<string | RelationshipRequestDescriptor>, requestOptions: RequestOptions, subsequentRequestsOptions?: RequestOptions, customUrl?: string, storePartialModels?: string): Observable<HalDocument<Model>>;
```

* `params`: `object | { [param: string]: string | string[] } | HttpParams`
  * optional
  * parameters which will be send in the request
  * * `requestOptions.params` is ignored in favor of `params` (TODO: change that in future versions of the lib)

* `includeMeta`: `boolean`
  * optional
  * if omitted or `falsy`, `Observable<Array<Model>>` is returned
  * if `truthy`, `Observable<HalDocument<Model>>` is returned (see [HalDocument](HalDocument))

* `requestOptions`: `RequestOptions`
  * optional
  * additional request options
  * those options will be used only for the main request, custom options for relationship calls can be set via `subsequentRequestsOptions`
  * `requestOptions.params` is ignored in favor of `params` (TODO: change that in future versions of the lib)

* `subsequentRequestsOptions`: `RequestOptions`
  * optional
  * when specified, the specified request options will be used for the relationship calls which do not have request options specified through `includeRelationships` parameter
  * if the specific relationship has request options specified in `includeRelationships`, `subsequentRequestsOptions` will be ignored for that API call

* `storePartialModels`: `boolean`
  * optional
  * default value: `false`
  * forces storing fetched models to the local store
  * see [find in DatastoreService](DatastoreService)

#### createNewModel

```js
createNewModel(recordData: object = {}): Model
```

* locally creates an instance of a model class which is passed through the constructor, `modelClass`
* NOTE: it does not tigger saving of newly created model
Your resource services must extend abstract `ModelService` class. `ModelService` gives a communication interface for HTTP requests.

```js
constructor(protected datastore: DatastoreService, private modelClass: {new(...args): Model });
```

### Methods

#### findOne

```js
findOne(modelId: string, includeRelationships: Array<string> = [], requestOptions: RequestOptions = {}, subsequentRequestsOptions: RequestOptions): Observable<Model>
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
  * additional options for relationship calls

#### find

```js
find(params: object): Observable<Array<Model>>;
```
```js
find(params: object, includeMeta: false): Observable<Array<Model>>;
```

```js
find(params: object, includeMeta: true): Observable<HalDocument<Model>>;
```

```js
find(params: object, includeMeta: boolean, includeRelationships: Array<string>, requestOptions: RequestOptions, subsequentRequestsOptions?: RequestOptions, customUrl?: string, storePartialModels?: string): Observable<HalDocument<Model>>;
```

* `params`: `object`
  * optional
  * parameters which will be send in the reqest

* `includeMeta`: `boolean`
  * optional
  * if omitted or `falsy`, `Observable<Array<Model>>` is returned
  * if `truthy`, `Observable<HalDocument<Model>>` is returned (see [HalDocument](HalDocument))

* `requestOptions`: `RequestOptions`
  * optional
  * additional request options
  * those options will be used only for the main request, custom options for relationship calls can be set via `subsequentRequestsOptions`

* `subsequentRequestsOptions`: `RequestOptions`
  * optional
  * additional options for relationship calls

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
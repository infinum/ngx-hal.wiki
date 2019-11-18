`HalModel` is an abstract class which enriches your models with the HAL functionalies.

```js
constructor(resource: RawHalResource = {}, private datastore: DatastoreService, public rawResponse?: HttpResponse<any>)
```

### Properties

* `endpoint`: `string`
  * used for build resource URLs
  * readonly
  * can be set via [`ModelConfig`](ModelConfig) decorator
  * default value: the value of `endpoint` property from the model decorator
  * NOTE: either this getter has to be implemented or `endpoint` must be specified in the model constructor

* `type`: `string`
  * return unique name of the model class specified in the model decorator

* `uniqueModelIdentificator`: `string`
  * returns unique model identificator
  * default: URL to the resource
  * [Guide: Overriding unique model identificator](UniqueModelIdentificatorOverriding)

* `id`: `string`
  * returns the model ID parsed from `self` link

* `networkConfig`: `NetworkConfig`
  * returns network config specified on a model level

* `isSaved`: `boolean`
  * return `true` if model is saved, `else` otherwise

* `selfLink`: `string`
  * GET: returns URL to the resource
  * SET: sets `selfLink` property of the model if it is not already set

* `links`: `RawHalLinks`
  * returns an object with the links to related resources

### Methods

### save

```js
save(requestOptions?: RequestOptions, buildUrlFunction?: (model: this, urlFromModel: string) => string): Observable<this>;
```

* calls `save` method on a datastore service
* see [`DatastoreService`](DatastoreService)

### update

```js
update(requestOptions?: RequestOptions, options: UpdateOptions<this> = {}): Observable<this>
```
* calls `update` method on a datastore service
* makes a PATCH request with changed properties only
* NOTE: it works with Attribute model properties only (omits hasOne and hasMany relationships) (TODO: implement handling hasOne and hasMany relationships)
* options
  * `specificFields`: Array<string>
    * optional
    * if provided, only the listed fields are taken in consideration while generating a payload (if they are changed)
  * `buildUrlFunction`
    * function used for generating the final request URL
    * optional
    * default: `model.endpoint`

### delete

```js
delete(): Observable<>;
```

* calls `delete` method on a datastore service which then makes `DELETE` request for the current model
* see [`DatastoreService`](DatastoreService)
* `options`
  * `specificFields`: `Array<string>`
    * optional
    * if provided, only the listed fields will occur in a payload
  * `changedPropertiesOnly`: `boolean`
    * if true, only changed properties will occur in a payload
    * `options.specificFields` and `options.changedPropertiesOnly` can be combined to retrieve only specified properties which are changed

#### getHalDocumentClass
```js
getHalDocumentClass<T extends this>(): HalDocumentConstructor<T>;
```

* returns `HalDocument` class which is defined on the model level

#### getRelationshipUrl

```js
getRelationshipUrl(relationshipName: string): string;
```

* returns URL for fetching `relationshipName` relationship

#### fetchRelationships

```js
fetchRelationships(relationshipNames: string | Array<string>): Observable<this>;
```

* it uses `fetchModelRelationships` in the background, check docs [there](DatastoreService)
* fetches one or more model relationships
* returns the original model
* the original model is fetched from the local store

#### getRelationship

```js
getRelationship<T extends HalModel>(relationshipName: string): T | HalDocument<T>;
```

* it returns a HAL model (for has-one relationships) or a HAL document (for has-many relationships)
* it does NOT make an API call
* if the resource is not in the local store, undefined will be returned

#### getPropertyData

```js
getPropertyData(propertyName: string): ModelProperty;
```

* returns the [information](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/model-property.interface.ts) about `propertyName` property

#### getEmbeddedResource

```js
getEmbeddedResource(resourceName: string): RawHalResource | undefined;
```

* returns HAL formatted object which represents a model (or models) under `resourceName` relationship
* returns `undefined` if such object does not exist in the resource response
* it searches for the object under `resource[resourceName]` and inside the `embedded` property, ie. `resource._embedded[resourceName]`

### generatePayload

```js
generatePayload(options: GeneratePayloadOptions): object;
```

* maps model attribute properties to a simple object and returns that object

### generateHeaders

```js
generateHeaders(): object;
```

* maps model header attribute properties to a simple object and returns that object

### Decorators

Model properties must be decorated with one of the following decorator:

* [Attribute](Attribute)
* [HasOne](HasOne)
* [HasMany](HasMany)



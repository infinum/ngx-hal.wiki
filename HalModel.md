`HalModel` is an abstract class which enriches your models with the HAL functionalies.

```js
constructor(resource: RawHalResource = {}, private datastore: DatastoreService)
```

### Properties

* `endpoint`: `string`
  * used for build resource URLs
  * readonly
  * default: `constructor.name`
  * can be set via [`ModelConfig`](ModelConfig) decorator

* `uniqueModelIdentificator`: `string`
  * returns unique model identificator
  * default: URL to the resource

### Methods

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

### Decorators

Model properties must be decorated with one of the following decorator:

* [Attribute](Attribute)
* [HasOne](HasOne)
* [HasMany](HasMany)



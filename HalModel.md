`HalModel` is an abstract class which enriches your models with the HAL functionalies.

```js
constructor(resource: RawHalResource = {}, private rawResponse?: HttpResponse<object>)
```

### Properties

* `endpoint`: `string`
  * used for build resource URLs
  * readonly
  * default: `constructor.name`
  * can be set via [`ModelConfig`](ModelConfig) decorator

### Decorators

Model properties must be decorated with one of the following decorator:

* [Attribute](Attribute)
* [HasOne](HasOne)
* [HasMany](HasMany)

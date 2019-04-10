`HasMany` is used for decorating model properties which consist of multiple other models of the same type. It takes one argument, [`HasManyOptions`](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/has-many-options.interface.ts), the type and the default values can be checked [`here`](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/has-many-options.interface.ts).

### Options

* `itemsType`: `ModelConstructor`
  * mandatory
  * a class which is used for creation of new elements

* `includeInPayload`: `boolean`
  * optional
  * if true, relationship link will be sent in `POST`/`PUT` requests

### Example

```js
import { HalModel, ModelConfig } from 'ngx-hal';

export class User extends HalModel {
  @HasMany({
    itemsType: Car
  })
  cars: Array<object>
}
```

In the example above, `user.cars` will contain an array of `Car` instances.

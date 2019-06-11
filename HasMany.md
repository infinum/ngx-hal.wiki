`HasMany` is used for decorating model properties which consist of multiple other models of the same type. It takes one argument, [`HasManyOptions`](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/has-many-options.interface.ts), the type and the default values can be checked [`here`](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/has-many-options.interface.ts).

### Options

* `itemsType`: `ModelConstructor`
  * mandatory
  * a class which is used for creation of new elements

* `includeInPayload`: `boolean`
  * optional
  * if true, relationship link will be sent in `POST`/`PUT` requests

* `externalName`: `string`
  * if your model property name and the property name fetched from the server are different, you can specify the external property name setting this property
  * this name will be used when parsing a response from server and also when generating a payload for sending it to the server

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

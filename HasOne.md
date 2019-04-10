`HasOne` is used for decorating model properties which are related to another model. It takes one argument, [`HasOneOptions`](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/has-one-options.interface.ts), the type and the default values can be checked [`here`](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/has-one-options.interface.ts).

### Options

* `includeInPayload`: `boolean`
  * optional
  * if true, relationship link will be sent in `POST`/`PUT` requests
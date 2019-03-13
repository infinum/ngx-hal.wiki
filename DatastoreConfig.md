A decorator used for configuring a datastore service. It takes one argument, [`DatastoreOptions`](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/datastore-options.interface.ts)

### Options

* `network`: `NetworkConfig`
  * see [NetworkConfig](NetworkConfig)
  * global network configuration
  * default values [here](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/network-config.interface.ts)

* `halDocumentClass`
  * sets a class on a datastore level which will be used instead of default `HalDocument` class (if not provided on a model level)

* `paginationClass`
  * if provided, an instance of that class will be created while creating `HalDocument` instance

### Example

```js
import { HttpClient } from '@angular/common/http';
import { DatastoreService, DatastoreConfig } from 'ngx-hal';

@DatastoreConfig({
  network: {
    baseUrl: 'mydomain.com'
  }
})
export class HalDatastoreService extends DatastoreService {
  constructor(public httpClient: HttpClient) {
    super(httpClient);
  }
}
```
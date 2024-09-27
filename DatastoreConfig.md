A decorator used for configuring a datastore service. It takes one argument, [`DatastoreOptions`](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/datastore-options.interface.ts)

### Options

- `network`: `NetworkConfig`

  - see [NetworkConfig](NetworkConfig)
  - global network configuration
  - default values [here](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/network-config.interface.ts)

- `halDocumentClass`

  - sets a class on a datastore level which will be used instead of default `HalDocument` class (if not provided on a model level)

- `paginationClass`

  - mandatory, an instance of that class will be created while creating `HalDocument` instance

- `cacheStrategy`: `CacheStrategy`

  - optional
  - defines which caching stragery should be used
  - [possible values](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/enums/cache-strategy.enum.ts)
  - default: `CacheStrategy.NONE`
  - for more information see [Caching Strategies](CachingStrategies)
  - when `CacheStrategy.CUSTOM`, `storage` property must be provided

- `storage` : `HalStorage`
  - required when `cacheStrategy` is set to `CacheStrategy.CUSTOM`
  - see [Custom Local Storage](CustomLocalStorage) guide

### Example

```js
import { HttpClient } from '@angular/common/http';
import { DatastoreService, DatastoreConfig } from 'ngx-hal';

@DatastoreConfig({
  network: {
    baseUrl: 'mydomain.com'
  },
  paginationClass: MyPagination
})
export class HalDatastoreService extends DatastoreService<MyPagination> {
  constructor(public httpClient: HttpClient) {
    super(httpClient);
  }
}
```

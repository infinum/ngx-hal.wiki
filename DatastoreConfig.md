A decorator used for configuring a datastore service. It takes one argument, [`DatastoreOptions`](https://github.com/infinum/ngx-hal/blob/master/projects/ngx-hal/src/lib/interfaces/datastore-options.interface.ts)

_Be aware that the decorator sets the values at the end of the class constructor which means that the values set by the decorator can override values which are set manually in the class constructor._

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
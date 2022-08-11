The library supports a few strategies for handling cache:

  * no caching at all (the default strategy)
  * [ETag based caching](EtagBasedCaching) - sending previously fetched `etag` in a `If-None-Match` header
  * fully custom solution where a custom implementation of `HalStorage` is provided (see [Custom Local Storage](CustomLocalStorage) guide)

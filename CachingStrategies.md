The library supports two strategies for caching:

  * no caching at all (the default strategy)
  * [ETag based caching](EtagBasedCaching) - sending previously fetched `etag` in a `If-None-Match` header


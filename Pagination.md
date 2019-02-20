`Pagination` is an optionated class. It gets instantiated by `HalDocument` class. It expects to get HAL resource as a first parameter in constructor.

It assumes that pagination information will be stored under `page` property of that HAL resource.


If your use case is different, you can TBD (suggestion: create an abstract class for pagination and support for specifying pagination class on DatastoreService level and on ModelService layer)
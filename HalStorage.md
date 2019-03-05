When fetching a model via `findOne` method, or when fetching a list of models via `find` method, fetched models will be automatically saved in memory.

The storage is used only when getting a relationship of a model.

### Example

```js
class User extends HalModel {
  @HasOne()
  car: Car;
}
```

When accessing `user.car`, the library checks the storage and if the resource `car` is found, that resource is returned, otherwise, `undefined` is returned.
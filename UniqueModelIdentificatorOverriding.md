# Overriding unique model identificator

`uniqueModelIdentificator` getter of the `HalModel` class can be overriden if needed. When overriding, `this.selfLink` is available.

### Example

```js
public get uniqueModelIdentificator(): string {
  return this.selfLink.split('/')[1];
}
```




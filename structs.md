- A struct is a generator with a final return which represents its value
- All calls to reads (except lazy ones) to the context must be preceded by the keyword ```yield```

> A simple example

```js
var struct = function* () {
  return {
    magic: yield this.read_with_args(t.bytes)(4),
    major: yield this.read(t.uint16),
    minor: yield this.read(t.uint16)
  }
};
```

> A more complicated example

```js
var version = function* () {
  return {
    major: yield this.read(t.uint16),
    minor: yield this.read(t.uint16)
  }
};

var struct = function* (count, length) {
  return {
    magic: yield this.read_with_args(t.bytes)(4),
    version: yield this.read(version),
    records: this.lazy_read_array_with_args(t.bytes, count, function (array_index, func) {
      return func(length);
    })
  };
};
```

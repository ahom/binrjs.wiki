## How does binr work?

> Input

* Some **binary data** that you want to parse.
* A **generator** corresponding to the **structure** of this binary data.

> Output

* The **value** returned by the generator.
* OR all the **read operations** performed by the generator as a tree.

## [>> Dig into the binr API](binr_api)

## Simple Example to get you started

> Let's say we want to parse the following C-struct

```c
struct my_struct
{
  char magic[4];
  uint16_t major;
  uint16_t minor;
};
```

> We just need to define the structure like this in js

```js
var binr = require('binr');
var t = binr.types;

var my_struct = function* () {
  return {
    magic: yield this.read_with_args(t.bytes)(4),
    major: yield this.read(t.uint16),
    minor: yield this.read(t.uint16)
  };
};
```

> Then all we have to do is ask binr to parse our data with this structure

```js
var data = [
  0x01, 0x02, 0x03, 0x04, // magic
  0x02, 0x00,             // major
  0x01, 0x00              // minor
];

binr.read(struct, data).then(function (result) {
  // Do what you want with the result returned !
  console.log(result);
}).catch(function (err) {
  // An error occured, handle it!
  console.log(err);
});
```
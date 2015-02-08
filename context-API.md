> seek

```js
this.seek(offset)
```

> seek

```js
this.seek(offset)
```

> skip

```js
this.skip(count)
```

> pos

```js
var pos = this.pos()
```

> read

```js
var result_promise = this.read(type);
```

> read_with_args

```js
var result_promise = this.read_with_args(type)(args...);
```

> read_array

```js
var results_promise = this.read_array(type, length);
```

> read_array_with_args

```js
var results_promise = this.read_array_with_args(type, length, apply_args)(args...);
```

> lazy_read

```js
var lazy_value= this.lazy_read(type);
```

> lazy_read_with_args

```js
var lazy_value= this.lazy_read_with_args(type)(args...);
```

> lazy_read_array

```js
var lazy_values = this.lazy_read_array(type, length);
```

> lazy_read_array_with_args

```js
var lazy_values = this.lazy_read_array_with_args(type, length, apply_args)(args...);
```
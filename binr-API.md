## Inputs

All calls in binr take two inputs:

- `type`: The structure of the data to parse. See all basic types available in binr.
- `data`: The data you want to parse. See all types of data accepted.

## Outputs

All outputs are promises, but depending on the type of call (`read` or `trace_read`) the result is either the value returned by the type you parsed or the read operations as a tree.

## Errors

All errors returned by the API are either:
 - synchronous exceptions (most likely if your input data is not of a valid type).
 - error objects from the promise's catch callback.

## Read
```js
var result_promise = binr.read(my_struct, my_data);
```

```js
var result_promise = binr.read_with_args(my_struct, my_data)(my_args...);
```

## Trace Read
```js
var result_promise = binr.trace_read(my_struct, my_data);
```

```js
var result_promise = binr.trace_read_with_args(my_struct, my_data)(my_args...);
```

## _with_args variants
In case your struct has some input parameters you can call it with read_with_args.
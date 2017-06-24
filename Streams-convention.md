From the [realtime streams discussion](https://github.com/audiojs/contributing/issues/18#issuecomment-243030042).

There are three generic possible types of streams, corresponding to notions of _data source_, _data transform_ and _data output_. In different stream worlds they are called differently, in _pull-streams_ that is _source_, _through_ and _sink_; in _classic streams_ that is _Readable_, _Transform_ and _Writable_.

In _audiojs_ we use plain function as a default package exports, with the signatures described below. Because we can wrap any of these functions easily to any stream interface.

## Source/Readable:

```js
// sync source
module.exports = function (options) {
  return function read (buffer|length?) {
    //if buffer is passed, it should be filled instead of created
    //if length is passed, a new buffer of that length should be created
    //return null to indicate end
    return buffer
  }
}

// async source
module.exports = function (options) {
  //pass null as a callback to indicate the end
  return function read (buffer|length?, cb) {
    //cb(null, null) to end
    //cb(error) to throw error
    cb(null, buffer)
  }
}
```

## Through/map:

```js
// sync through
module.exports = function (options) {
  return function transform (buffer) {
    //return null to end
    return buffer
  }
}

// async through
module.exports = function (options) {
  return function transform (buffer, cb) {
    //cb(null, null) to end
    //cb(error) to throw error
    cb(null, buffer)
  }
}
```

By coincidence, _transform_ is very similar to _read_ by signature.

## Sink/destination/writable:

```js
// sync sink
module.exports = function (options) {
  return function write (buffer) {
    // do stuff
    // throw error
    // if buffer is null - end writer
  }
}

// async sink
module.exports = function (options) {
  //do urgent end
  write.end = function () {}  

  return write;

  function write (buffer, cb) {
    // do stuff
    // if buffer is null - plan ending
    cb(err, data);
  }
}
```

Note that returned function may have `end` method defined to explicitly and urgently :exclamation: end stream. That is valid for all types of streams.
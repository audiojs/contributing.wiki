From the [realtime streams discussion](https://github.com/audiojs/contributing/issues/18#issuecomment-243030042).

Audio components provide functional factory as `main` export, `./stream.js` for [stream](https://nodejs.org/api/stream.html) interface and `./pull.js` for [pull-stream](https://github.com/pull-stream/pull-stream) interface.

Source/readables:

```js
// sync source
module.exports = function (options) {
  //pass optional pre-created buffer to fill
  return function read (buffer?) {
    //return null to end
    return buffer
  }
}

// async source
module.exports = function (options) {
  //pass null as a callback to indicate the end?
  return function read (cb) {
    //cb(null, null) to end
    //cb(error) to throw error
    cb(null, buffer)
  }
}
```

Through/map:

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

Sink/destination/writable:

```js
// sync sink
module.exports = function (options) {
  return function write (buffer) {
    // do stuff
    // throw error
    // or return null to end
  }
}

// async sink
module.exports = function (options) {
  return function write (buffer, cb) {
    // do stuff
    // how do we end or throw error here?
    cb(err|null, data|null);
  }
}
```
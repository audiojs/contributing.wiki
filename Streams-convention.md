From the [realtime streams discussion](https://github.com/audiojs/contributing/issues/18#issuecomment-243030042).

Audio components provide functional factory as main export, `./stream.js` for [stream](https://nodejs.org/api/stream.html) interface and `./pull.js` for [pull-stream](https://github.com/pull-stream/pull-stream) interface.

Source/readables:

```js
// sync source
module.exports = function (options) {
  return function () {
    return <buffer|null>
  }
}

// async source
module.exports = function (options) {
  return function (cb) {
    cb(null, <buffer|null>)
  }
}
```

Through/map:

```js
// sync through
module.exports = function (options) {
  return function (buffer) {
    return <buffer|null>
  }
}

// async through
module.exports = function (options) {
  return function (buffer, cb) {
    cb(null, <buffer|null>)
  }
}
```

Sink/destination/writable:

```js
// sync sink
module.exports = function (options) {
  return function (buffer) {
    // do stuff
  }
}

// async sink
module.exports = function (options) {
  return function (buffer, cb) {
    // do stuff
    cb()
  }
}
```

Returning null ends stream.
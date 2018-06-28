dWebChannel combines [dwStreams](https://github.com/dwcore/dws2) into a `Channel` on the dWeb and kills the entire combined dwStream if it closes or if it fails.


## Table of Contents

- [Background](#background)
- [Installation](#installation)
- [Usage](#usage)

## Background

When using standard `stream.pipe(dest)` the `source` within the `pipe` wrapper can't be destroyed if the destination ejects a `close` call or an underlying error. You are also not able to provide a callback to tell when then pipe has finished. So we moved to `Channels`.

`dWebChannel` does these two things for you


## Installation

```
npm install @dwcore/channel
```
```
yarn add @dwcore/channel
```

## Usage

Simply pass the dwStreams you want to channel together to dWebChannel and add an optional callback

``` js
var dWebChannel = require('@dwcore/channel')
var fs = require('fs')

var dwChannelSource = fs.createReadStream('/dev/random')
var dwChannelDestination = fs.createWriteStream('/dev/null')

dWebChannel(dwChannelSource, dwChannelDestination, function(err) {
  console.log('Channel finished', err)
})

setTimeout(function() {
  dwChannelDestination.destroy() // when dest is closed dWebChannel will destroy dwChannelSource
}, 1000)
```

You can use dWebChannel to pipe more than two streams together as well

``` js
var dwChannelTransform = someTransformStream()

dWebChannel(dwChannelSource, dwChannelTransform, anotherDwChannelTransform, dwChannelDestination, function(err) {
  console.log('Channel finished', err)
})
```

If `dwChannelSource`, `dwChannelTransform`, `anotherDwChannelTransform` or `dwChannelDestination` closes all of them will be destroyed.

Similarly to `stream.pipe()`, `dWebChannel()` returns the last dwStream passed inside, so you can do:

```
return dWebChannel(dwStream1, dwStream2) // returns dwStream2
```

Note that `dWebChannel` attaches error handlers to the dwStreams to do internal error handling, so if `dwStream2` emits an
error in the above scenario, it will not trigger a `proccess.on('uncaughtException')` if you do not listen for it.



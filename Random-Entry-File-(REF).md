Persistent Reading/Writing To dPack Files. Stored In Random Memory by [dwrem](https://github.com/distributedweb/dwrem) and then written to disk by [dwres](https://github.com/distributedweb/dwres).


## Table of Contents

- [Background](#background)
- [Installation](#installation)
- [Usage](#usage)
- [API](#api)
- [Related Projects](#related-projects)
- [Why Decentralized Internet](#why-the-internet-must-have-a-decentralized-alternative)
- [Bench On The dWeb](#bench-on-the-dweb)
- [License](#license)
- [Copyright](#copyright)

## Background
When receiving a dPack file that has been fragmented over the network, putting that file back together can be a difficult process. Due to the distributed nature of [dWeb](https://github.com/distributedweb/dweb), we use `dwREF` to write each fragment (taking each random piece of a file received, throughout various parts of a file) to disk, without having to open and close the file continuously which would end up causing many issues, including a hit to network performance and the local performance of a user's computer/server. 

If you are receiving a file in multiple pieces in a distributed system it can be useful to write these pieces to disk one by one in various places throughout the file without having to open and close a file descriptor all the time.

In simple words, when you open a file, the operating system creates an entry to represent that file and store the information about that opened file. So if there are 100 files opened in your operating system, then there will be 100 entries somewhere within the kernel. These entries are represented by integers like `104, 105, 106`. These entry integers are what we call `File Descriptors` or as you will find in the library code source `FD` or `fd`. So it is just an integer number that uniquely represents an opened file in operating system. If your process opens 10 files then your Process table will have 10 entries for file descriptors.

Since the file is fragmented across the network, it wouldn't be pragmatic to open and close a file 10,000 times. So we create `dwREF`.

## Installation

### Install With NPM

```sh
npm install dwrem
```

### Install With YARN

```sh
yarn add dwrem
```

## Usage

``` js
var dwREF = require('dwref')
var dPackFile = dwREF('dpack.json')

dPackFile.dPackWrite(10, Buffer.from('dpack'), function(err) {
  dPackFile.dPackRead(10, 5, function(err, buffer) {
    console.log(buffer)
    dPackFile.dPackClose(function() {
      console.log('dPack file is closed')
    })
  })
})
```

dPack file will use an open file descriptor. When you are done with the dPack file you should call `dPackFile.dPackClose()`.

## API

#### `const dPackFile = dwREF(dPackFileName, [options])`

Create a new dPack file in memory. Options include:

``` js
{
  truncate: false,
  size: someSize,
  readable: true,
  writable: true  
}
```

#### `dPackFile.dPackWrite(offset, buffer, [callback])`

Write a buffer at a specific offset.

#### `dPackFile.dPackRead(offset, length, callback)`

Read a buffer at a specific offset. Callback is called with the buffer read.

#### `dPackFile.dPackRemove(offset, length, callback)`

Will truncate the file if offset + length is larger than the current file length.
Is otherwise a noop.

#### `dPackFile.dPackClose([callback])`

Close the underlying file descriptor.

#### `dPackFile.dPackKill([callback])`

Unlink the underlying file.

#### `dPackFile.on('open')`

Emitted when the file descriptor has been opened. You can access the FD using `dPackFile.fd`.
You do not need to wait for this event before doing any reads/writes.

#### `dPackFile.on('close')`

Emitted when the file has been closed.

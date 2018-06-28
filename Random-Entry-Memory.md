Works alongside [dwref](https://github.com/distributedweb/dwref) and maintains dwref's read/write data in memory.


## Table of Contents

- [Background](#background)
- [Installation](#installation)
- [Usage](#usage)
- [Related Projects](#related-projects)
- [Why Decentralized Internet](#why-the-internet-must-have-a-decentralized-alternative)
- [Bench On The dWeb](#bench-on-the-dweb)
- [License](#license)
- [Copyright](#copyright)

## Background
Works alongside [dwref](https://github.com/distributedweb/dwref) and maintains dwref's read/write data in memory.

## Installation

### Install With NPM

```sh
npm install @dwcore/rem
```

### Install With YARN

```sh
yarn add @dwcore/rem
```

## Usage

``` js
var dwrem = require('@dwcore/rem')
var dPackFile = dwrem()

dPackFile.dPackWrite(0, Buffer.from('greetings'), function () {
  dPackFile.dPackWrite(5, Buffer.from(' martian'), function () {
    dPackFile.dPackRead(0, 11, console.log) // returns Buffer(hello world)
  })
})
```

You can also initialize a `dwrem` instance with a `Buffer`:

```js
var dPackFile = dwrem(Buffer.from('greetings martian'))
```

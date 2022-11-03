[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

# FAQ

1. [How do I see console output for the library?](#console-output)
1. [How do I prevent error pages (e.g. 404, 500) from being cached?](#status-codes)

---

<a name="console-output"></a>
### How do I see console output for the library?
Just add apicache to the DEBUG environment variable in Node, and witness the beauty that is the [debug](https://www.npmjs.com/package/debug) library.  This library has virtually no dependencies, but **debug** was worth including!
```
$ export DEBUG=apicache
```

<a name="status-codes"></a>
### How do I prevent error pages (e.g. 404, 500) from being cached?
In version [0.3.0](https://github.com/kwhitley/apicache/commit/850a42d6d01fae67bb5d19fb4f8e05bb752e66b6), statusCode white and black listing support was added to the options/config under the `statusCodes` attribute.

```js
import apicache from 'apicache'

apicache.options({
  statusCodes: {
    include: [],
    exclude: []
  }
})
```

##### Example 1: Whitelisting successful 200 responses (all codes other than 200 are rejected)
```js
import express from 'express'
import apicache from 'apicache'
const app = express()

// only statusCode 200 is included
const cache = apicache.options({ statusCodes: { include: [200] }}).middleware

app.get('/someroute', cache('1 week'), (req, res) => {
  res.json({ cached: true })
})

app.get('/failure', cache('1 week'), (req, res) => {
  res.status(404).json({ cached: false })
})
```

##### Example 2: Blacklisting only 500 and 404 responses (all other codes are accepted)
```js
import express from 'express'
import apicache from 'apicache'

const app = express()

// only statusCodes 404 and 500 will be rejected
const cache = apicache.options({ statusCodes: { exclude: [404, 500] }}).middleware

app.get('/someroute', cache('1 week'), (req, res) => {
  res.status(400).json({ cached: true })
})

app.get('/failure', cache('1 week'), (req, res) => {
  res.status(500).json({ cached: false })
})
```


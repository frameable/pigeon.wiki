> #### June 2022
> Automerge 1.0.1-preview7 vs Pigeon 1.4.0\
> Time to perform number of cumulative updates\
> Lower is better

![perf](https://user-images.githubusercontent.com/199934/173146641-1d3fc812-4e84-449f-adff-47cc6eceba68.svg)


```javascript
// test.js
const Auto = require(process.env.AUTO || 'pigeon')

const items = {}

for (const i of Array(3).keys()) {
  const id = rstr()
  const item = { id, description: rstr(2) }
  items[id] = item
}

let doc1 = Auto.from({ items })
let doc2 = Auto.clone(doc1)

const start = Date.now()

for (const i of Array(10000 + 1).keys()) {
  for (const item of Object.values(items)) {
    const tmp1 = Auto.change(doc1, d => d.items[item.id].description = rstr(2))
    const changes = Auto.getChanges(doc1, tmp1)
    const result = Auto.applyChanges(doc2, changes)
    doc2 = Array.isArray(result) ? result[0] : result
    doc1 = tmp1
  }
  if (i && i % 1000 == 0) {
    console.log(process.env.AUTO, i, Date.now() - start)
  }
}

function rstr(n=1) {
  return [...Array(n).keys()].map(x => Math.random().toString(36).substring(2)).join('')
}
```


```
$ AUTO=pigeon node test.js 
pigeon 1000 1941
pigeon 2000 4294
pigeon 3000 6612
pigeon 4000 9105
pigeon 5000 11388
pigeon 6000 13654
pigeon 7000 15898
pigeon 8000 18344
pigeon 9000 20496
pigeon 10000 22676
```

```
$ AUTO=automerge node test.js 
automerge 1000 15059
automerge 2000 48570
automerge 3000 102270
automerge 4000 176585
automerge 5000 269426
automerge 6000 388947
automerge 7000 527247
automerge 8000 686933
automerge 9000 868962
automerge 10000 1072902
```
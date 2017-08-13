**.has(selector)**

Checks if at least one of the nodes contains the selector

**Parameters**

- selector (String) A string for testing against the nodes

**Example**

```js
let Q = new Query();
console.log(Q.select("a").has('.class'));
```

**Returns**

Boolean
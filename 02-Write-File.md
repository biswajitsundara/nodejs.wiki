## Write content to file
```js
const fs = require("fs");

const content = "This is a sample text";
fs.writeFile("sample.txt", content, (err) => {
  if (err) {
    console.error;
    return;
  }
});
```

## Read content from file
```js
const fs = require("fs");

fs.readFile("sample.txt", "utf8", (err, data) => {
  if (err) throw err;
  console.log(data);
});
```
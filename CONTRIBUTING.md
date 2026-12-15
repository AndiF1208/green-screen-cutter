# Contributing

Run the check from the repository root with Node.js installed.

```sh
node -e 'const html = require("node:fs").readFileSync("index.html", "utf8"); new (require("node:vm").Script)(html.match(/<script>([\s\S]*?)<\/script>/)[1]);'
```

Open an issue first for bigger changes so we can discuss the approach.
Keep pull requests small and focused.

The MIT license applies to contributions.

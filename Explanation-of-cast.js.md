This is a line-by-line explanation of [bin/cast.js](https://github.com/wurde/scripts/blob/master/bin/cast.js). It's 54 lines total and 22 lines if you remove comments. It is the script that runs scripts. After running `npm link` you'll have access to an alias `cast` that executes this file via any terminal.

```javascript
Line 1: #!/usr/bin/env node
```

It starts with a [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)). When [npm link](https://docs.npmjs.com/cli/link) runs it looks at the [bin config](https://docs.npmjs.com/files/package.json#bin) defined in `package.json`. This shebang ensures `cast` is started with the Node executable.

```javascript
Line 3: 'use strict'
```

This line enables [strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode). It's a way of opting-in to a restricted variant of JavaScript. It accomplishes three tasks:

1. Eliminates some JavaScript silent errors by changing them to throw errors. 
2. Fixes mistakes that make it difficult for JavaScript engines to perform optimizations: strict mode code can sometimes be made to run faster than identical code that's not strict mode.
3. Prohibits some syntax likely to be defined in future versions of ECMAScript.

```javascript
Line  9: const fs = require('fs')
Line 10: const path = require('path')
```

These two lines import built-in Node modules ([fs](https://nodejs.org/api/fs.html) and [path](https://nodejs.org/api/path.html)). The `fs` module is used to check if a file exists. The `path` module is used to dynamically build a file path.

```javascript
Line 16: const command = process.argv[2]
Line 17: const script_path = path.join(__dirname, '..', 'commands', command + '.js')
```

These two lines creates two constants. The first constant takes the third argument passed via the terminal. It says 2, but that's because Array indices start at 0. The second constant builds a path to the relevant file in the `commands/` directory. Notice it's appending a `.js` file extension (important for when you're adding your own files).

```javascript
Line 23: if (!command) {
Line 24:   console.error('usage: cast <command> [<args>]\n')
Line 25:   process.exit(1)
Line 26: }
```

Lines 23 to 26 checks to make sure the user gave the `cast` alias a command to run. If it's undefined then it prints usage text and exits with an error.

```javascript
Line 32: if (!fs.existsSync(script_path)) {
Line 33:   console.error(`Missing script: ${script_path}`)
Line 34:   process.exit(1)
Line 35: }
```

Lines 32 to 35 checks if a file exists. If the file doesn't exist then it prints an error message and exits.

```javascript
Line 41: const script = require(script_path)
```

Line 41 imports the script. The value here is whatever you assign to `module.exports` in the script.

```javascript
Line 47: if (script) {
Line 48:   console.log(`Running script: ${script_path}`)
Line 49:   script(process.argv)
Line 50: } else {
Line 51:   console.error(`Script is not a function.`)
Line 52:   process.exit(1)
Line 53: }
```

Lines 47 to 53 checks if something was imported from the script and attempts to invoke it. If the import is undefined then it prints an error message and exits.

Here is the full contents of `bin/cast.js`:

```javascript
#!/usr/bin/env node

'use strict'

/**
 * Dependencies
 */

const fs = require('fs')
const path = require('path')

/**
 * Constants
 */

const command = process.argv[2]
const script_path = path.join(__dirname, '..', 'commands', command + '.js')

/**
 * Check command argument exists
 */

if (!command) {
  console.error('usage: cast <command> [<args>]\n')
  process.exit(1)
}

/**
 * Check script exists
 */

if (!fs.existsSync(script_path)) {
  console.error(`Missing script: ${script_path}`)
  process.exit(1)
}

/**
 * Require script
 */

const script = require(script_path)

/**
 * Run script
 */

if (script) {
  console.log(`Running script: ${script_path}`)
  script(process.argv)
} else {
  console.error(`Script is not a function.`)
  process.exit(1)
}

```
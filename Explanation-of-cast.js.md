This is a line-by-line explanation of [bin/cast.js](https://github.com/wurde/scripts/blob/master/bin/cast.js). It's 54 lines total and 22 lines if you remove comments. It is the script that runs scripts. After running `npm link` you'll have access to an alias `cast` that executes this file via any terminal.

```javascript
Line 1: #!/usr/bin/env node
```

It starts with a [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)). When [npm link](https://docs.npmjs.com/cli/link) runs it looks at the [bin config](https://docs.npmjs.com/files/package.json#bin) defined in `package.json`. This shebang ensures `cast` is started with the Node executable.

It uses two built-in Node.js modules `fs` and `path`. It assigns the **command** constant to `process.argv[2]`, which is the third argument in the argument vector. Then it builds a path that should reference the relevant script file in the `commands/` directory. Notice that it appends the `.js` file extension to the **command** constant. It then does two checks; the first looks to see if you passed it a command argument and the second checks that the script file exists. It then requires the script and runs the script.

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
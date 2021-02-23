# Challenges

## Upgrading Node and NPM

On one of my devices, I upgraded my global npm from 6.14.x to 7.x and Node from 14.x to 15.x mid-project; this seemed to have overwritten global installations: daily-use commands, such as `mocha` or `npm test`: `mocha`, were now having issues.

### Mocha

```powershell
js-capstone $ mocha
Command 'mocha' not found, but can be installed with:
...
```

### npm test

It wasn't just global dependencies acting up; local dependencies were popping up where they hadn't before.  
```
23 verbose stack Error: command failed (...)
$HOME/.nvm/versions/node/v15.9.0/lib/node_modules/npm/node_modules/@npmcli/promise-spawn/index.js:64:27
```

```powershell
npm ERR! code 1
npm ERR! path /mnt/d/freeCodeCampJS/js-capstone
npm ERR! command failed
npm ERR! command sh -c mocha

npm ERR! A complete log of this run can be found in:
npm ERR!     $HOME/.npm/_logs/2021-02-23T17_52_28_892Z-debug.log
```

The truncated contents of the debug log:

```powershell
23 verbose stack Error: command failed
23 verbose stack     at ChildProcess.<anonymous> ($HOME/.nvm/versions/node/v15.9.0/lib/node_modules/npm/node_modules/@npmcli/promise-spawn/index.js:64:27)
23 verbose stack     at ChildProcess.emit (node:events:378:20)
23 verbose stack     at maybeClose (node:internal/child_process:1067:16)
23 verbose stack     at Process.ChildProcess._handle.onexit (node:internal/child_process:301:5)
24 verbose pkgid js-capstone@0.1.0
25 verbose cwd /mnt/d/freeCodeCampJS/js-capstone
26 verbose Linux 4.4.0-19041-Microsoft
27 verbose argv "$HOME/.nvm/versions/node/v15.9.0/bin/node" "$HOME/.nvm/versions/node/v15.9.0/bin/npm" "test"
28 verbose node v15.9.0
29 verbose npm  v7.5.4
```

To be continued...

## Subsequent Install Fails with npm 7, React 17, and Google Firebase Hooks 2.2.0

NPM package [react-firebase-hooks](https://www.npmjs.com/package/react-firebase-hooks) at version 2.2.0 it is associated with the following React 17 error message when trying to install dependencies.

**`npm i`**

```powershell
npm ERR! code ERESOLVE
npm ERR! ERESOLVE unable to resolve dependency tree
npm ERR!
npm ERR! While resolving: js-capstone@0.1.0
npm ERR! Found: react@17.0.1
npm ERR! node_modules/react
npm ERR!   react@"^17.0.1" from the root project
npm ERR!
npm ERR! Could not resolve dependency:
npm ERR! peer react@"^16.8.0" from react-firebase-hooks@2.2.0
npm ERR! node_modules/react-firebase-hooks
npm ERR!   react-firebase-hooks@"^2.2.0" from the root project
npm ERR!
npm ERR! Fix the upstream dependency conflict, or retry
npm ERR! this command with --force, or --legacy-peer-deps
npm ERR! to accept an incorrect (and potentially broken) dependency resolution.

(...)
```

> **Fix the upstream dependency conflict, or retry
this command with --force, or --legacy-peer-deps
to accept an incorrect (and potentially broken) dependency resolution**

Apparently, a relevant difference between `npm` versions 3 to 6 and version 7 is that [npm 7 will not ignore peer dependencies](https://docs.npmjs.com/cli/v7/using-npm/config#legacy-peer-deps) on installation. To reset the behavior of npm 7 in this regard, the `--legacy-peer-deps` flag can be added to the installation command: `npm i --legacy-peer-deps` 

Finally, by using this flag, `npm` was able to install dependencies.

But there's another challenge ahead: an apparent semantic error in a JavaScript function.

## Same Input, Different Output from one CashRegister

I was having an incredible bug where I could pass the same "cash in drawer" amount to a CashRegister, and receive $5 bills when quarters should have been given instead.

The most astounding thing is that I could pass the unit tests on freeCodeCamp, but not in my own project's unit tests. I could get the correct output in the console by running the script, transpiled and not, on Node itself. But no matter what, that final test kept failing.

To be continued...
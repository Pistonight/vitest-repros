# vitest issue repro

## Steps to repro
1. Clone the repo
2. Run
    ```
    npm i
    npm run repro
    ```
3. Observe the error
    ```
     RUN  v4.1.5 /home/yourname/dev/vite-playground

     ❯ src/woba.test.ts (0 test)

    ⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯ Failed Suites 1 ⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯

     FAIL  src/woba.test.ts [ src/woba.test.ts ]
    Error: Cannot find module '/home/yourname/dev/vite-playground/node_modules/wobawoba/b' imported from /home/yourname/dev/vite-play
    ground/node_modules/wobawoba/a.js
    ⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯


     Test Files  1 failed (1)
          Tests  no tests
       Start at  20:28:10
       Duration  105ms (transform 13ms, setup 0ms, import 0ms, tests 0ms, environment 0ms)
    ```
## Sympotoms
Here are what I found would make it work which should be useful to
narrow down the root cause:


### Add `.js` extension
0. Reset the state with `git checkout .`
1. Edit `wobawoba/a.js` and change `./b` to `./b.js`
2. Run `npm run repro`
3. Observe the test now pass.

### Remove `"type": "module"`
0. Reset the state with `git checkout .`
1. Delete `"type": "module",` in `package.json`
2. Run `npm run repro`
3. Observe the test now pass.

### Import from non-`node_modules`
0. Reset the state with `git checkout .`
1. Change `wobawoba` to `../wobawoba` in `src/woba.test.ts`
2. Run `npm run repro`
3. Observe the test now pass.

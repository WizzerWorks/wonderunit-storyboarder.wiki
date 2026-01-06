To list what the usage lifecycle scripts are, use '_npm run_' in the project directory.

`````
% npm run
Lifecycle scripts included in storyboarder@3.0.0:
  start
    npm-run-all --parallel start:*
  test
    mocha $(find test -name '*[!renderer].test.js') && electron-mocha --renderer test/*.renderer.test.js test/**/*.renderer.test.js && electron-mocha test/**/*.main.test.js
  postinstall
    electron-builder install-app-deps

available via `npm run-script`:
  start:xr
    webpack --mode=development --watch --progress --config configs/xr/webpack.config.js
  start:ar
    webpack --mode=development --watch --progress --config configs/ar/webpack.config.js
  start:shot-generator
    webpack --mode=development --watch --progress --config configs/shot-generator/webpack.config.js
  start:shot-explorer
    webpack --mode=development --watch --progress --config configs/shot-explorer/webpack.config.js
  start:language-preferences
    webpack --mode=development --watch --progress --config configs/language-preferences/webpack.config.js
  start:print-project
    webpack --mode=development --watch --progress --config configs/print-project/webpack.config.js
  start:server
    cd server && npm run start
  start:electron
    cross-env NODE_ENV=development electron .
  dist:mac
    npm run build && electron-builder build -m --arm64 --x64
  dist:win
    npm run build && electron-builder build -w
  dist:linux
    npm run build && electron-builder build -l
  dist
    npm run build && build -mwl
  clean:fixtures
    git checkout test/fixtures && git clean test/fixtures -f
  clean:xr
    trash src/js/xr/dist
  clean:ar
    trash src/js/ar/dist
  prefs
    echo ~/Library/Application\\ Support/Storyboarder/pref.json
  prefs:reveal
    open ~/Library/Application\ Support/Storyboarder
  build-xr-demo
    cross-env XR_STANDALONE_DEMO=true npm run build:xr && node scripts/build-vr-demo.js
  build-thumbnails
    electron test/views/thumbnail-renderer/main.js
  build:xr
    webpack --mode=production --progress --config configs/xr/webpack.config.js
  build:ar
    webpack --mode=production --progress --config configs/ar/webpack.config.js
  build:shot-generator
    webpack --mode=production --progress --config configs/shot-generator/webpack.config.js
  build:shot-explorer
    webpack --mode=production --progress --config configs/shot-explorer/webpack.config.js
  build:language-preferences
    webpack --mode=production --progress --config configs/language-preferences/webpack.config.js
  build:print-project
    webpack --mode=production --progress --config configs/print-project/webpack.config.js
  build:server
    cd server && npm run build
  build
    npm-run-all build:*
  deploy:prod
    node ./scripts/deploy.js
`````
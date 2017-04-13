## CI test
We use [nightwatch](http://nightwatchjs.org/) to run our CI test suites across supported browsers automatically. All configs for nightwatch can be found in [terra-toolkit](https://github.com/cerner/terra-ui/blob/master/packages/terra-toolkit/lib/nightwatch.json)

### Syntax Guide
Prefer to use `expect` syntax, which provide much more functionalities. Like [before()](http://nightwatchjs.org/api#expect-before) can help use to test asynchronous function more efficient and reliable. We will clean all `assert` syntax to `expect` one.

You can follow this [example code in slide panel](https://github.com/cerner/terra-core/blob/master/packages/terra-slide-panel/tests/nightwatch/slide-panel-spec.js). 

### Terra Toolkit documentation
CI test doc can be found in [here](https://github.com/cerner/terra-ui/tree/master/packages/terra-toolkit/docs)

### Debug
Currently, we can't set the breakpoint or use `console.log` in nightwatch tests. If you fail nightwatch default test suites and have no clues with error messages, please check your `selenium-debug.log` under your package. If tests only fail in the default browser, the cause may be the ES6 syntax/feature which requires polyfill.

If you just want to run tests in one config with all error details, please run in your package:
```shell
./node_modules/terra-toolkit/lib/scripts/nightwatch-process.js --config tests/nightwatch.conf.js -e default-tiny --verbose
```

### Default browser
Nightwatch will run all CI tests on phatomJS by default.

### Chrome browser
It's still on the construction. But you can manually test in chrome:
1. Run `terra-site` locally, or set `browser.pause(100000)` in your nightwatch test.
2. Hit the url, which starts with `http://localhost:8080/#/tests/{component}/`, you also can hit the url by your IP address in your IE VM.

You can also setup the automatical chrome test locally by following [this instruction](http://nightwatchjs.org/gettingstarted/#chromedriver).

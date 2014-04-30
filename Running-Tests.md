Running tests is fairly easy. First of all, start the test server:

```shell
$ make test-server
./node_modules/test-agent/bin/js-test-agent server --growl
path.existsSync is now called `fs.existsSync`.
HTTP Server running on port: 8789, serving: /Users/kewisch/mozilla/github/ical.js
Listening on port: 8789
Loading config file '/Users/kewisch/mozilla/github/ical.js/test-agent-server.js'
```


Now point your browser to [http://localhost:8789/test-agent/](http://localhost:8789/test-agent/) to open the testing UI. In the top pane, select the tests to run using Ctrl+Click. Then you can execute the test. I'd suggest skipping the performance tests, they take very long to run.

As long as you have `make test-server` running, any time you save one of the files in lib/ or test/ the changed tests will run.

When writing new tests, just follow the style of the other tests. If you need help on the assertation commands, check the [chai documentation](http://chaijs.com/api/assert/).
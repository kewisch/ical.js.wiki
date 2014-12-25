Running tests is fairly easy. They can be run in the browser or in node.js. To make sure ical.js works in both environments the tests should also be run in both environments, but you can be fairly certain it works if it passes in at least one environment.

Unless you are testing performance regressions, I'd suggest skipping the performance tests, they take very long to run. If you are working on a part of the code that is performance sensitive (like the parser or recurrence expansion code) you should run these tests at least twice, once before you make changes to see how fast they are on your machine and once at the end to see if the numbers have changed.

# Installing the prerequisites

If you haven't already done this, you should execute `npm install` to make sure the test agent module is installed. On windows, I recently got an error like this:

```
Error: ENOENT, stat 'C:\Users\kewisch\AppData\Roaming\npm'
```

This seems to be an error with the node windows package. Simply creating that directory solved the issue for me. 

# Running tests in the browser

First of all, start the test server using `make test-server`. You will get the following output:

```shell
$ make test-server
./node_modules/test-agent/bin/js-test-agent server --growl
path.existsSync is now called `fs.existsSync`.
HTTP Server running on port: 8789, serving: /Users/kewisch/mozilla/github/ical.js
Listening on port: 8789
Loading config file '/Users/kewisch/mozilla/github/ical.js/test-agent-server.js'
```

Now point your browser to [http://localhost:8789/test-agent/](http://localhost:8789/test-agent/) to open the testing UI. If you are running windows and getting a blank screen at this point, it may be that the config file has not been correctly generated. End the server, run `make test-agent-config` and start it up again.

In the top pane, select the tests to run using Ctrl+Click. Then you can execute the test.

As long as you have `make test-server` running, any time you save one of the files in lib/ or test/ the changed tests will run.

# Running tests in the command line via node
If the browser tests don't work out for you, you can also run the tests via command line using node.js. To do so, run `make test-node`. You will get the following output:

```shell
$ make test-node
./node_modules/mocha/bin/mocha --ui tdd \
                test/helper.js \
                test/*_test.js \
                test/acceptance/*_test.js \
                test/performance/*_test.js

  ...........................................................
```

To skip the performance tests here, you need to temporarily edit the Makefile and remove the `test/performance/*_test.js` line from the target. Be sure to also remove the backslash on the line before so it knows where the command ends.

If you would like a different test output, you can also add `--reporter $(REPORTER)` after `--uid tdd` in the Makefile, this will use the reporter defined at the top of the Makefile, which is currently the Spec reporter.

# Writing new tests
When writing new tests, just follow the style of the other tests. If you need help on the assertation commands, check the [chai documentation](http://chaijs.com/api/assert/).
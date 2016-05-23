# Why not use benchmark.js
Chuhai uses benchmark.js internally. Benchmark.js does not include any reporters or runners. To combine benchmark.js with a test runner, especially an asyconouys one like AVA, can be difficult.

# Where is the runner?
Currently Chuhai does not include a runner.  Use node directly (for loop in a shell script works well) or the tape test runner.  Tape test runner (including blue-tape and babel-tape-runner) works well, even without tape tests.  However, unlike AVA, using a Tape runner all files are run in a single process.  I may add a runner in the future.

# Why not Matcha?
Matcha is cool.  But is is primarally a runner and reporter.  It's internal reporters are not suited for aycrouous running and the exposed api does not integrate easily with test runners.  Also, Matcha follows the mocha style of test configuration, using implicit globals.  Chuhai follows along the lines of Tape and AVA.  Also, the Matcha test runner, like Tape and unlike AVA, runs all files in a single process.

# No ES6 support?
This depends on the test runner.  Try AVA or babel-tape-runner.

# Can I use custom reporters?
Currently no.  Chuhai contains a single reporter, the test reporter is the responsibility of the test runner.  I hope to improve this.
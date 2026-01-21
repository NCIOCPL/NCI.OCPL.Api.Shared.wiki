Load testing is performed via [Apache JMeter](https://jmeter.apache.org/). Configuration files and Docker files may be found in the project's `tools/load-test-webapis` directory.

# Running a load test

To change which environment the tests run against, change the `host` entry in `config/config.properties`.

Execute the tests via the `run.sh` script.  This will run the tests in a headless mode via a Docker container.  Aside from Docker, no other software needs to be installed.

Check for leaking sockets by running `sudo lsof -u elasticsearch -a -i tcp`.  During a load test, the number of open sockets should remain low, and fairly constant.

# Configuration

To edit the larger test configuration, you must first install JMeter locally via `brew install jmeter`.  You will also need OpenJDK, installed via `brew install openjdk'.

Run the configuration GUI via the `gui.sh` script.  This tool should be used configuring set ups, and NOT for running the tests.

The load tester is configured to mirror how the web apis are used in production with similar requests.  APIs are configured with individual controllers reflecting each of the applications on the Cancer.Gov site.


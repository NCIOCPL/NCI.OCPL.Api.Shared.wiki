Load testing is performed via [Apache JMeter](https://jmeter.apache.org/). Configuration files and Docker files may be found in the project's `tools/load-test-webapis` directory.

# Running a load test

To change which environment the tests run against, change the `host` entry in `config/config.properties`.

Execute the tests via the `run.sh` script.  This will run the tests in a headless mode via a Docker container.  Aside from Docker, no other software needs to be installed.

Check for leaking sockets by running `sudo lsof -u elasticsearch -a -i tcp`.  During a load test, the number of open sockets should remain low, and fairly constant.

# Configuration

To edit the larger test configuration, you must first install JMeter locally via `brew install jmeter`.  You will also need OpenJDK, installed via `brew install openjdk'.

Run the configuration GUI via the `gui.sh` script.  This tool should be used configuring set ups, and NOT for running the tests.

The load tester is configured to mirror how the web apis are used in production with similar requests.  APIs are configured with individual controllers reflecting each of the applications on the Cancer.Gov site.

# Results

JMeter's output is data-oriented without much explanation.

```
Starting standalone test @ January 28, 2026 1:45:04 PM EST (1769625904445)
Waiting for possible Shutdown/StopTestNow/HeapDump/ThreadDump message on port 4445
summary +     22 in 00:00:28 =    0.8/s Avg:  1243 Min:    22 Max:  5622 Err:     0 (0.00%) Active: 1 Started: 1 Finished: 0
summary +    205 in 00:00:27 =    7.5/s Avg:   219 Min:    16 Max:  5107 Err:     0 (0.00%) Active: 2 Started: 2 Finished: 0
summary =    227 in 00:00:55 =    4.1/s Avg:   318 Min:    16 Max:  5622 Err:     0 (0.00%)
summary +    327 in 00:00:30 =   10.9/s Avg:   219 Min:    17 Max:  6498 Err:     0 (0.00%) Active: 3 Started: 3 Finished: 0
summary =    554 in 00:01:25 =    6.5/s Avg:   260 Min:    16 Max:  6498 Err:     0 (0.00%)
summary +    479 in 00:00:30 =   16.0/s Avg:   198 Min:    16 Max:  6637 Err:     0 (0.00%) Active: 4 Started: 4 Finished: 0
```

This should be read as columns:
- The first column is the number of requests in an amount of time, followed by the number of requests per second. (e.g. 22 requests in 28 seconds is 0.8 requests per second)
- **Avg**: Average response time in milliseconds
- **Min**: Minimum rate (per second)
- **Max**: Maximum rate (per second)
- **Error**: The number of errors and the percentage of requests that resulted in errors.
- Lines with the "Active", "Started" and "Finished" labels are the number of simulated users

Ideally, the "Error" display will always be 0.  If not, check the log in `results/result.jtl`.
- Seeing a high rate of errors in early tests followed by a decrease may mean the APIs hadn't been started yet and needed a "warm up" period.
- `ConnectionTimeoutException` means the API server did not connect quickly enough.  (Connection time out may be adjusted in the test plan.  Ideally as a default for all tests.)
- `SocketTimeoutException` means the connection was established successfully, but the socket timed out while waiting to read the response data from the server.
- Incorrect status codes may be either a data issue (e.g. a `404` not found status) or a failure in the API (e.g. a `500` internal server error). The server's Windows event viewer's Application log (**NOT** the IIS logs) should provide details of server errors.

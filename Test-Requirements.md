I invite people to join me in creating a framework for benchmarking mobile app development tools. These test requirements were derived from this [tweet](https://twitter.com/rsatter42/status/1233090290862280704), comments about the tweet, and [TechEmpower Framework Benchmarks](https://github.com/TechEmpower/FrameworkBenchmarks) to write the test requirements.

The goal is to benchmark how a mobile app written using a framework performs against the native implemented app. 

#Tests
***
Here is the list of initial tests. 

1. General - Benchmark general performance of an app.
  * Compile time - how long does it take to compile an app.
  * Packaging time - how long does it take to package an app.
  * Size of app - the size of the app compiled.
  * Size of package - the size of the package to be uploaded to test distribution and stores.
  * Load time of the app - how long does it take to open an app the first time.
2. JSON Serialization - Test the framework's ability to serialize and deserialize JSON. The file contains the data to load into the database for usage in database testing.
3. Database - Test the framework's database performance.
  * Create records - 
  * Retrieve a record
  * Retrieve multiple records
  * Update a record
  * Delete records
4. UI - Test UI
  * Rendering performance
  * Responsiveness


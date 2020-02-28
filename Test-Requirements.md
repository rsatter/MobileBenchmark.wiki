I invite people to join me in creating a framework for benchmarking mobile app development tools. These test requirements based on this [tweet](https://twitter.com/rsatter42/status/1233090290862280704), comments about the tweet, and [TechEmpower Framework Benchmarks](https://github.com/TechEmpower/FrameworkBenchmarks) to write the test requirements.

The goal is to benchmark how a mobile app written using a framework performs against the native implemented app. 

#Tests
***
Here is the list of initial tests. The test app is completely self contained. The app will not test network connectivity since Internet access by devices is completely variable.

1. General - Benchmark general performance of an app.
  * Development tests - These tests are measurements that impact developers.
    * Compile time - measure the length of time to compile an app.
    * App size - measure the size of the package that is to be uploaded to a device or simulator for testing during development.
    * App Load - measures the length of time it takes to load and run the app on a device or simulator.
  * Production tests - These tests are measurement for shipping the app to test or app stores.
    * Compile time - measure the length of time to compile and package an app for upload to a distribution site or app store.
    * App size - measure the size of the package that is to be uploaded to a distribution site or app store.
    * Compile time - how long does it take to compile and package an app.
    * App size - how big is the package that is to be uploaded to a distrubution site or app store.
    * App Load - how fast does the app load unto a device or simulator.
how long does it take to open an app the first time when the app is not running on a device.
2. JSON Serialization - Test the framework's ability to serialize and deserialize JSON. The file contains the data to load into the database for usage in database testing.
  * JSON 
    * Measure the length of time to read a file and deserialize it into a collection of objects.
  * M
3. Database - Test the framework's database performance.
  * Create records - measue long does it take to create records from the objects deserialized from a text file using the frameworks database API.
  * Retrieve a record - retrieve a record and display.
    * Static data - measure  loading a screen with data from the database.
    * Dynamic data - te
 This includes testing objects hydrated data pulled from the database and objects that include dynamic properties.
  * Retrieve multiple records - retrieve a list of records and display them. This measures how quickly the app can retrieve the complete list and display the first set of records.
  * Update a record - update a record. 
  * Delete records
4. UI - Test UI
  * Rendering performance
  * Responsiveness


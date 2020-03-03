I invite people to join me in creating a framework for benchmarking mobile app development tools. These test requirements based on this [tweet](https://twitter.com/rsatter42/status/1233090290862280704), comments about the tweet, and [TechEmpower Framework Benchmarks](https://github.com/TechEmpower/FrameworkBenchmarks) to write the test requirements.

The goal is to benchmark how a mobile app written using a framework performs against the native implemented app. 

# Tests
***
Here is the list of initial tests. The test app is self-contained. The app will not test network connectivity since Internet access by devices is variable.

1. General - Benchmark general performance of an app.
  * Development tests - These tests are measurements that impact developers.
    * Compile time - measure the length of time to compile an app.
    * App size - measure the size of the package that is to be uploaded to a device or simulator for testing during development.
    * App Load - measures the length of time it takes to load and run the app on a device or simulator.
  * Production tests - These tests are measurement for shipping the app to test or app stores.
    * Compile time - measure the length of time to compile and package an app for upload to a distribution site or app store.
    * App size - measure the size of the package uploaded to a distribution site or app store.
    * App Load - measure the length of time it takes to open an app the first time when the app is not running on a device.
2. JSON Serialization - Test the framework's ability to serialize and deserialize JSON. The file contains the data to load into the database for usage in database testing.
  * Deserialize - deserialize a local file containing JSON objects.
    * Measure the length of time to read a file and deserialize it into a collection of objects.
    * Measure the memory usage.
    * Measure the CPU usage.
  * Serialize - serialize collection into a local file as JSON.
    * Measure the length of time to read a file and deserialize it into a collection of objects.
    * Measure the memory usage.
    * Measure the CPU usage.
3. Database - Test the framework's database performance.
  * Create records - test to create records from the objects deserialized from a text file using the frameworks database API.
    * Measure the length of time to read a file and deserialize it into a collection of objects.
    * Measure the memory usage.
    * Measure the CPU usage.
  * Retrieve a record - tests to retrieve a record and display.
    * Static data - test to retrieve and display static data.
      * Measure the length of time to read a record from the database and display the data.
      * Measure the memory usage.
      * Measure the CPU usage.
    * Dynamic data - test to retrieve and display dynamic data. Dynamic data is simple math calculations.
      * Measure the length of time to read a record from the database, calculate dynamic properties, and display the data.
      * Measure the memory usage.
      * Measure the CPU usage.
  * Retrieve multiple records - retrieve a list of records and display them. This measures how quickly the app can retrieve the complete list and display the first set of records.
    * Static data - test to retrieve and display a list of static data.
      * Measure the length of time to read data from the database and display the list.
      * Measure the memory usage.
      * Measure the CPU usage.
    * Dynamic data - test to retrieve and display a list of dynamic data. Dynamic data is simple math calculations.
      * Measure the length of time to read data from the database and display the list.
      * Measure the memory usage.
      * Measure the CPU usage.
  * Update a record - test updating a record. 
    * Measure the length of time to update data in the database.
    * Measure the memory usage.
    * Measure the CPU usage.
  * Delete a record - test deleting a record. 
    * Measure the length of time to delete data in the database.
    * Measure the memory usage.
    * Measure the CPU usage.
4. UI (Optional) - Test UI [Expand this section]
  * Rendering performance - tests of rendering a UI
    * Simple UI - test rendering a simple UI.
      * Measure the length of time to render UI.
      * Measure the memory usage.
      * Measure the CPU usage.
    * Complex UI - test rendering a complex UI.
      * Measure the length of time to render UI.
      * Measure the memory usage.
      * Measure the CPU usage.
  * Responsiveness - test the speed of UI events.
    * Measure the length of time between touching a button and firing event to handle button click.

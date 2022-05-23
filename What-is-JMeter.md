Welcome to the performance-Testing- wiki!
# What is JMeter

* Tool or Application for performance testing
* Free & Open Source
* Built with Java
  
***
# Features of JMeter :
* Completely free
* for performance testing of a variety of applications
* Web | API | FTP | DB
* Option for Recording
* Inbuilt components for adding assertions & reporting
* Extensible using plugins
* JMeter is a server-side performance testing tool
   
***

#    How to setup JMeter:

* Check java is installed java -version-15  [Click Here](https://www.techspot.com/downloads/5552-java-15-jdk.html)
* Download JMeter [Click Here](https://jmeter.apache.org/download_jmeter.cgi) 
* Unzip
* Start JMeter
* bin/jmeter.bat (win) bin/jmeter.sh (mac/linux)

***

     
#    How to prepare for a Performance Test:
* Get approvals & authorizations
* Application & Environment
* Requirements for the test - What to test, Scenarios
* Test Data
* Expected behavior or performance OR Baseline
* Reporting Format
   
***

#    Test Plan:
* is a like a project where all the elements of the performance test are added
* It saves as a .jmx file
* Inside JMeter the Test Plan stores & displays the elements of the test in a tree view
* A minimal test will consist of the Test Plan, a Thread Group & one or more Samplers [Click Here](https://docs.google.com/document/d/1RPPi1nBPPrdWZUKtZIOyJZC_5CfMJjkU6_UYMWNtTLA/edit)
      
***

#    Thread Group:
* A Thread Group is a collection of threads
* Every JMeter test plan starts with this element
* Each thread represents one user using the application under test
* In a thread group element, we can define the
* No of the users (threads)
* Ramp up & down
* Loops / iterations
   
***

#    Controllers:
* JMeter has two types of Controllers - Samplers & Logical Controllers
   
***

#    Samplers:
* Tell JMeter to send requests to a server & wait for a response
* They are processed in the order they appear in the tree
* Each sampler (except Flow Control Action) generates one or more sample results
  
***

#    Logical Controllers:
* determine the order in which Samplers are processed
* let you customize the logic that JMeter uses to decide when to send requests
  
***

#    Listeners:
* Components that show the result of the samplers
* Tree | Table | Graphs
* Also provide means to view, save, read saved test results
* Listeners are processed at the end of the scope in which they are found
* Listeners can use a lot of memory if there are a lot of samples
* To minimize the amount of memory needed, use the Simple Data Writer
  
***

#    How to generate Report:
* On cmd prompt
* Goto the location of JMeter bin folder
* JMeter -n -t “location of imx file” -l “location of result file CSV”
  
***

#    Assertions:
* Assertion = Check or Validation
* Check Actual = Expected
* processed after every sampler in the same scope
   
***

#    Config Elements:
* to set up defaults & variables for later use by samplers
* processed at the start of the scope in which they are found, i.e. before any samplers in the same scope
   
***

#    Timers:
* to add a delay (pause) before sampler request
* By default, the JMeter thread executes samplers in sequence without pausing
* If more than 1 timer is used in Thread Group, JMeter will take the sum of the timers to pause
* Can be added as children of samplers or controllers
   
***

#    Pre-Processors:
* executes prior to a Sampler Request
* modify the settings of a Sample Request Or update variables
   
***

#    Post-Processors:
* executes after a Sampler Request
* to process the response data, to extract values from it
   
***

#    Test Fragment:
* a special type of controller used with the Include Controller & Module Controller is not executed unless referenced by either a Module Controller or an Include_Controller.
* This element is purely for code reuse within Test Plans
   
***

#    Non-Test Elements:
* HTTP Mirror Server
* HTTP(s) Test Script Recorder Property Display
   
***

#    Execution order:
* Configuration elements
* Pre-Processors
* Timers
* Sampler
* Post-Processors (unless SampleResult is null) Assertions (unless SampleResult is null) Listeners (unless SampleResult is null)
   
***

#    Best practices:
* Always do performance testing on a separate env - not used for other activities 2. Run your tests with the same infrastructure, network stats, etc. - consistent results | compare with baseline
* Create a more realistic test - add think time
* Add some ramp up, Do not start directly with 1000 users and
* Always have a baseline to compare your test
* JMeter checks the server performance & does not care for browser render time 7. Focus on the areas that need performance testing based on the user scenario
* Always document your results
   
***

#   For more information
* Contacts with: [ Omar Brimo || Hammad Farooq ]
* To download java and JMeter and Blazemeter you can see links inside the slide.
* Vedio1 - Vedio2
        
***
Here you can show all the information above in a PDF [Click Here](https://github.com/brimo80/performance-Testing-/blob/main/Performance%20testing%20using%20JMeter%20.pdf) 
***

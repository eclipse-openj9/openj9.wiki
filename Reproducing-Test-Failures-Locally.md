## General steps
1. Ensure machine is set up with [test prereqs](https://github.com/eclipse/openj9/blob/master/test/docs/Prerequisites.md).
1. Download and put the SDK you want to test somewhere on the machine
1. clone openjdk-tests repo, and run get.sh script (if you have not picked up an SDK to test, this script can also grab one for you)
1. Set some environment variables to a) give location of SDK b) set what platform, implementation and version  c) optionally, say what tests you want to compile 
1. configuration step (which generates test targets applicable to the platform, implementation and version)
1. compile step (which fetches test material and compiles it, based on build.xml files in the test directories)
1. execution step (runs the test target you provide)

--------------------------------------------------
To reproduce (install [test prereqs](https://github.com/eclipse/openj9/blob/master/test/docs/Prerequisites.md) on machine if not present).

## Specific scenarios 
Below are a list of common scenarios.  As you can see, the approach to running the different groups of tests is very similar. With minimal changes to environment variables and target names, a great variety of test scenarios can be run.  These instructions can be used for running any group of tests (functional|system|openjdk|external|perf) on any JDK version (8|9|10|11), any JDK implementation (openj9|hotspot|sap|ibm), and any platform/spec (linux_x86-64_cmprssptrs|linux_390-64_cmprssptrs|macos_x86-64| etc).  For more details, please see the  [OpenJ9 Test Documentation](https://github.com/eclipse/openj9/blob/master/test/README.md).

## Functional tests
### Run extended functional tests on jdk8_x86-64_linux_openj9 SDK
* Build or unpack the jdk8_x86-64_linux_openj9 SDK to /someLocation
* git clone https://github.com/AdoptOpenJDK/openjdk-tests.git (to /testLocation) 
* cd openjdk-tests
* ./get.sh -t /testLocation/openjdk-tests -p x64_linux -i openj9
* cd TestConfig
* export environment variables matching the SDK under test ( `export JAVA_BIN=/someLocation/jre/bin export SPEC=linux_x86-64_cmprssptrs export JDK_VERSION=8 export JDK_IMPL=openj9 export BUILD_LIST=functional` ) - for jdk8, JAVA_BIN -> jre/bin
* make -f run_configure.mk
* make compile
* make _extended.functional

### Run the sanity tests in the functional/JLM_Tests directory on jdk8_x86-64_linux_openj9 SDK
* Build or unpack the jdk8_x86-64_linux_openj9 SDK to /someLocation
* git clone https://github.com/AdoptOpenJDK/openjdk-tests.git (to /testLocation) 
* cd openjdk-tests
* ./get.sh -t /testLocation/openjdk-tests -p x64_linux -i openj9
* cd TestConfig
* export environment variables matching the SDK under test ( `export JAVA_BIN=/someLocation/jre/bin export SPEC=linux_x86-64_cmprssptrs export JDK_VERSION=8 export JDK_IMPL=openj9 export BUILD_LIST=functional` ) - for jdk8, JAVA_BIN -> jre/bin
* make -f run_configure.mk
* make compile
* make -C ../functional/JIT_Test -f autoGen.mk _sanity

## System tests
### Run sanity system tests on jdk10_x86-64_linux_openj9 SDK
* Build or unpack the jdk10_x86-64_linux_openj9 SDK to /someLocation
* git clone https://github.com/AdoptOpenJDK/openjdk-tests.git (to /testLocation) 
* cd openjdk-tests
* ./get.sh -t /testLocation/openjdk-tests -p x64_linux -i openj9
* cd TestConfig
* export environment variables matching the SDK under test ( `export JAVA_BIN=/someLocation/bin export SPEC=linux_x86-64_cmprssptrs export JDK_VERSION=10 export JDK_IMPL=openj9 export BUILD_LIST=systemtest` )
* make -f run_configure.mk
* make compile
* make _sanity.system

## OpenJDK tests
### Run sanity openjdk tests on jdk11_x64_macos_hotspot SDK
* Build or unpack the jdk11_x64_macos_hotspot SDK to /someLocation
* git clone https://github.com/AdoptOpenJDK/openjdk-tests.git (to /testLocation) 
* cd openjdk-tests
* ./get.sh -t /testLocation/openjdk-tests -p x64_mac -i hotspot
* cd TestConfig
* export environment variables matching the SDK under test ( `export JAVA_BIN=/someLocation/bin export SPEC=macos_x86-64 
 export JDK_VERSION=11 export JDK_IMPL=hotspot export BUILD_LIST=openjdk_regression` )
* make -f run_configure.mk
* make compile
* make _sanity.openjdk

### Run specific test class from openjdk tests on jdk11-linux-s390x-openj9 SDK
For this example, let's run a currently excluded test, java/lang/Class/GetModuleTest.java found in [exclude file](https://github.com/AdoptOpenJDK/openjdk-tests/blob/master/openjdk_regression/ProblemList_openjdk11-openj9.txt)
* Build or unpack the jdk11-linux-s390x-openj9 SDK to /someLocation
* git clone https://github.com/AdoptOpenJDK/openjdk-tests.git (to /testLocation) 
* cd openjdk-tests
* ./get.sh -t /testLocation/openjdk-tests -p s390x_linux -i hotspot
* cd TestConfig
* export environment variables matching the SDK under test 
( 
`export JAVA_BIN=/someLocation/bin 
export SPEC=linux_390-64_cmprssptrs 
export JDK_VERSION=11 
export JDK_IMPL=hotspot 
export BUILD_LIST=openjdk_regression 
export JDK_CUSTOM_TARGET=java/lang/Class/GetModuleTest.java` 
)
* make -f run_configure.mk
* make compile
* make _jdk_custom





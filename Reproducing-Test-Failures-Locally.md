To reproduce locally on a machine, the general steps are:
1. Ensure machine is set up with test prereqs[test prereqs](https://github.com/eclipse/openj9/blob/master/test/docs/Prerequisites.md).
1. Download and put the SDK you want to test somewhere on the machine
1. clone openjdk-tests repo, and run get.sh script (if you have not picked up an SDK to test, this script can also grab one for you)
1. Set some environment variables to a) give location of SDK b) set what platform, implementation and version  c) optionally, say what tests you want to compile 
1. configuration step (which generates test targets applicable to the platform, implementation and version)
1. compile step (which fetches test material and compiles it, based on build.xml files in the test directories)
1. execution step (runs the test target you provide)

--------------------------------------------------

Specific use cases to better describe the general steps outlined above:

To reproduce (install [test prereqs](https://github.com/eclipse/openj9/blob/master/test/docs/Prerequisites.md) on machine if not present).

1. Unpack the SDK you want to verify against to /someLocation  (in the example below, we assume xLinux opejdk10 openj9)
1. git clone https://github.com/AdoptOpenJDK/openjdk-tests.git (to /testLocation)
1. cd openjdk-tests
1. ./get.sh -t /testLocation/openjdk-tests -p x64_linux -i openj9
1. cd TestConfig
1. export environment variables matching the SDK under test ( export JAVA_BIN=/someLocation/bin export SPEC=linux_x86-64_cmprssptrs export JDK_VERSION=10 export JDK_IMPL=openj9 export BUILD_LIST=systemtest )
1. make -f run_configure.mk
1. make compile
1. make _sanity.system (or any other of the targets defined in the playlist.xml files in test directories, prepended with _)

Note: these instructions can be used for running any type of tests (not just system, but also functional, openjdk, external/application, etc).
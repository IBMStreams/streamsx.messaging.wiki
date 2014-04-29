To get started with developing the messaging toolkit.

1. Clone the repository to your local file system.
1. Install Maven
1. Once Maven is installed, export M2_HOME="Mavin_Install_Location"
1. Go to the root of the toolkit (com.ibm.streamsx.messaging)
1. Type "ant"

This will invoke the Ant Build.  build.xml will in turn invoke Maven to download all dependencies required for Kafka.  MQTT dependencies are already included as part of the toolkit.  Once the dependencies are downloaded, build.xml will proceed to build the java files and call spl-make-toolkit.

To import this toolkit project into Streams Studio:

1. Install "Egit" into Streams Studio  (https://www.eclipse.org/egit/)
1. In the Git Repositories View, click on the "Clone a Git Repitory" button
1. Once the repository is cloned into your file system, import the com.ibm.streamsx.messaging project into Studio.



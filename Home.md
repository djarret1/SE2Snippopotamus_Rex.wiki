This wiki will document the requirements and manual testing for each component of the Snippopotamus Rex application.

# Snippopotamus Rex 

## Purpose

The application will allow developers to store interesting, useful, and commonly used code snippets in a centralized location. The developer can organize their snippets in by using custom tags. Snippets can be shared with other developers through a moderated, centralized server. An Eclipse plugin will allow the developer to import commonly-used code snippets into the Eclipse IDE from their local snippet collection, or from the central server.

## Logging in

In order to login to use any server related features you must first create a user in the Admin application while the Server is running. There currently exists a **test_user** account which you can use to demonstrate functionality.

## Testing 

### **In order to run unit tests related to Server.class, the Python server application must be running. From within the project select server.py and run as a Python Run before running unit tests.**


## Links to Applications

[Snippopotamus Rex Client Application](https://github.com/djarret1/SE2Snippopotamus_Rex)

[Snippopotamus Rex Admin Application](https://github.com/Tvega27/SE2Snippopotamus_Rex_Admin/)

[Snippopotamus Rex Server Application](https://github.com/djarret1/SnippopotamusServer)

## Documentation
[Requirements](https://github.com/djarret1/SE2Snippopotamus_Rex/wiki/SR-Requirements)

[Server Command Documentation](https://github.com/djarret1/SE2Snippopotamus_Rex/wiki/Server-Command-Documentation)

[Client App Use Cases](https://github.com/djarret1/SE2Snippopotamus_Rex/wiki/Client-App-Use-Cases)

[Server App Use Cases](https://github.com/djarret1/SE2Snippopotamus_Rex/wiki/Admin-App-Use-Cases)

[Tests](https://github.com/djarret1/SE2Snippopotamus_Rex/wiki/SR-Tests)

[Sprint Backlog](https://github.com/djarret1/SE2Snippopotamus_Rex/wiki/Sprint-Backlogs)

[Product Backlog](https://github.com/djarret1/SE2Snippopotamus_Rex/wiki/Product-Backlog)

[Sprint 1 Burndown Chart](https://github.com/djarret1/SE2Snippopotamus_Rex/wiki/Sprint-Burndown-Chart)

[Sprint 2 Burndown Chart](https://github.com/djarret1/SE2Snippopotamus_Rex/wiki/Sprint-2-Burndown-Chart)

[Sprint 3 Burndown Chart](https://github.com/djarret1/SE2Snippopotamus_Rex/wiki/Sprint-3-Burndown-Chart)

## Installation Instructions

## Snippopotamus Rex (Client)

1. Install Java 9 (http://www.oracle.com/technetwork/java/javase/downloads/jdk9-downloads-3848520.html)
2. Get Eclipse IDE for Java Developers (http://www.eclipse.org/downloads/eclipse-packages/)
3. Import the Snippopotamus Rex client application project into Eclipse (https://github.com/djarret1/SE2Snippopotamus_Rex)

## Snippopotamus Rex (Admin)

1. Install Java 9 (http://www.oracle.com/technetwork/java/javase/downloads/jdk9-downloads-3848520.html)
2. Get Eclipse IDE for Java Developers (http://www.eclipse.org/downloads/eclipse-packages/)
3. Import the Snippopotamus Rex admin application project into Eclipse (https://github.com/Tvega27/SE2Snippopotamus_Rex_Admin/)

## Snippopotamus Rex (Server)

1. Install Java 9 (http://www.oracle.com/technetwork/java/javase/downloads/jdk9-downloads-3848520.html)
2. Install Python 3.6+ (https://www.python.org/downloads/)
3. Get Eclipse IDE for Java Developers (http://www.eclipse.org/downloads/eclipse-packages/)
4. Install PyDev (within Eclipse select help->Eclipse MarketPlace, then search for and install PyDev)
5. Install ZeroMQ 4.0.4 (http://zeromq.org/intro:get-the-software)
6. Install the Python bindings for ZeroMQ (from cmd line 'pip install pyzmq' OR see http://zeromq.org/bindings:python for more instructions)
7. Import the Snippopotamus Rex server application project into Eclipse (https://github.com/djarret1/SnippopotamusServer)
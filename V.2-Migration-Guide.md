In version 2 of NetCom2 at lot has changed.

The key focus of this Version was, to introduce a more NIO friendly environment. This lead to more modularity within the framework. Also, there are some packages and classes, that have been relocated or out right been deleted.

### Rule of Thumb:

Most of the important features are still where they are. If you encounter any issue with a wrong import (either the class or the package cannot be found) whilst using a sophisticated IDE (like IntelliJ for example) , try to delete that import and let the IDE find the corresponding class.

### Relocations

The following Classes have been relocated:

#### Session

The Session is no longer found within the pacakage import `com.github.thorbenkuck.netcom2.network.shared.session`, but in `com.github.thorbenkuck.netcom2.network.shared`. The session package was not needed and only introduced complexity, that was unnecessary. The Session is a part of both the Client and the Server and can be found in the shared package.

**This is a big issue with most Programms**
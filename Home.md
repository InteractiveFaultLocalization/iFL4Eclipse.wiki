Welcome to the iFL4Eclipse wiki!

This Wiki contains information about the development and research processes and the status of iFL4Eclipse.

## Setup and execution environment

The preparation of the execution environment for iFL4Eclipse is consist of there step.

### Install or extract Eclipse IDE

Our plug-in currently tested with [Eclipse IDE](https://www.eclipse.org/) 2019-03, but we do not know any compatibility related issue with later Eclipse versions. You are able to use either the pre-installed or portable version.

**Note:** currently there is a known error in the installation process, which prevent to update the plug-in with its newer version. If you wish to replace the already installed version of iFL4Eclipse with a newer version, please reset your Eclipse (reinstall or re-extract) to its factory state and install the plug-in as described below. *Sorry for the inconvenient!*

### Install iFL4Eclipse plug-in

You are able to install our plug-in by using the *Install New Software wizard* of Eclipse IDE.

1. download our newest [release of iFL4Eclispe](https://github.com/sed-szeged/iFL4Eclipse/releases)
1. exctract it into desired location
1. install the plug-in
    1. start Install New Software wizard of Eclipse IDE
    1. add the extracted folder as local source
    1. follow the on-screen instructions
1. restart your Eclipse when noted
1. copy `key` file into your Eclipse install directory, next to `eclipse.exe`

### Setup logging environment

iFL4Eclipse use a strictly local graph database server to monitor user activity. These features serve our research agenda, but you are able to use full functionality of our plug-in without logging.

#### Logging graph database server

The plug-in use a Germlin server of [Apache TinkerPop™](http://tinkerpop.apache.org/) graph computing framework for graph databases to store user activity events.

1. download the Gremlin server from [Apache TinkerPop™](http://tinkerpop.apache.org/)
1. extract it to a desired location
1. 


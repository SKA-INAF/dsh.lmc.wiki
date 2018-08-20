# **Logging Guidelines**
You must conform to the following logging guidelines when developing Tango devices for the project.

## **Logging macros**  
When developing Tango devices and additional classes in the project you shall use the logging macros provided by the *Logger* helper class (add #include <Logger.h> in your header list). The logging macros internally perform logging to Tango device targets and also logging to syslog as described in SKA Logging Guidelines. 

Here are the available macros to be used in different situations:

1. *Inside Tango devices*:  `_FATAL_LOG`, `_ERROR_LOG`, ` _WARN_LOG`, `_INFO_LOG`, `_DEBUG_LOG`   
  Example: `_INFO_LOG("This is an info log message with data "<<data<<"...");`  
2. *Outside Tango devices* (e.g. to log in the name of a device):  `__FATAL_LOG`, `__ERROR_LOG`, ` __WARN_LOG`, `__INFO_LOG`, `__DEBUG_LOG`   
  Note the double underscore in prefix. You shall pass a device instance (Tango::DeviceImpl*) to log in the name of that device.   
  Example: `__ERROR_LOG(dev,"This is an info log message with data "<<data<<"...");`  

The above macro automatically log towards the attached and enabled log targets (including syslog) at configured levels. The log message sent to Tango log targets (console/file/device) is made up of a predefined part (automatically set by the Tango core) plus a message formatted as follows:   

`[CLASS NAME]::[FCN NAME]() - Log message`

Example:  `1482360581 [140324827555584] INFO mid_dish_0001/elt/master EventCallBack::process_event() - Event received`    

NB: Need to fix log message source information for templated methods.

The message format for syslog target is instead configurable from the rsyslog configuration files. See examples reported in the SKALoggingGuidelines. 

## **Logging Configuration**
Three predefined logging targets can be attached to each device in conformance with SKA Logging Guidelines:

1. *Element log target*: a Tango Log Consumer device present in the Tango Dish LMC facility (dubbed *ElementLogger*) 
2. *Central log target*: a Tango Log Consumer device present in the Tango TM-Dish facility (dubbed *CentralLogger*)
3. *Storage log target*: a rsyslog server running in the Dish LMC system.

Logging towards these predefined targets can be enabled/disabled via a set of device properties defined in the base device (named *LMCDevice*):

* *`EnableCentralLogTarget`*: To enable/disable logging towards Central log target device (aka CentralLogger)
* *`EnableElementLogTarget`*: To enable/disable logging towards Element log target device (aka ElementLogger)
* *`EnableStorageLogTarget`*: To enable/disable logging towards rsyslog server

Default logging levels and target names can be configured from a set of device properties:

* *Central log target*
  * *`EnableCentralLogTarget`*: To enable/disable logging towards Central log target device (aka CentralLogger)
  * *`LoggingTargetCentral`*: Pre-configured Central logging target, i.e. CentralLogger device server name
  * *`loggingLevelCentral_default`*: Default logging level to Central logging target (0=OFF, 1=FATAL, 2=ERROR, 3=WARNING, 4=INFO, 5=DEBUG). The default according to SKA Logging Guidelines is 3=WARNING

* *Element log target*
  * *`EnableElementLogTarget`*: To enable/disable logging towards Element log target device (aka ElementLogger)
  * *`LoggingTargetElement`*: Pre-configured Element logging target, i.e. ElementLogger device server name
  * *`loggingLevelElement_default`*: Default logging level to Element logging target (0=OFF, 1=FATAL, 2=ERROR, 3=WARNING, 4=INFO, 5=DEBUG). The default according to SKA Logging Guidelines is 4=INFO. 

* *Storage log target*
  * *`EnableStorageLogTarget`*: To enable/disable logging towards rsyslog server
  * *`LoggingTargetStorage`*: Pre-configured Storage logging target, e.g. hostname of rsyslog server (e.g. localhost)
  * *`loggingLevelStorage_default`*: Default logging level to Element logging target (0=OFF, 1=FATAL, 2=ERROR, 3=WARNING, 4=INFO, 5=DEBUG). The default according to SKA Logging Guidelines is 4=INFO. 
  * *`SyslogFacility`*: Syslog facility flag, e.g. set to *local6* by default. See device property doc for additional info on alternative values.

Logging levels per target are instead implemented as READ-WRITE memorized attributes:

* *`loggingLevelCentral`*: Current log level for Central log target
* *`loggingLevelElement`*: Current log level for Element log target
* *`loggingLevelStorage`*: Current log level for Storage log target

Logging level are memorized attributes and hence persisted after device restart and system reboot.  
Clients can change the above log levels simply by using the corresponding write commands provided by the Tango Core. 

All the listed properties and attributes are defined in the base device (*LMCDevice*) and are automatically added in your device if you inherit from it. 
You must only take care of registering them in the TangoDB, e.g. manually using Jive or programmatically using scripts (see script dir). 









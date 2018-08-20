# Configure and startup DSH.LMC

I managed to build and install the project with success and now what?   
Here are the steps you need to follow to take DSH.LMC control system up and running:

## **1. Pre-requisites**
1.  Start up mysql server in your system (if it is not enabled by default at OS startup). Here are the recipes:   
 * Ubuntu/Debian: `sudo /etc/init.d/mysqld start` 
 * RedHat: `service mysqld start`(with root privileges)
2. Start up TangoDB in your system (if it is not enabled by default at OS startup). There are different possibilities:
 * Use the script provided by Tango: `tango start|stop|restart|status` 
 * To enable TangoDB automated startup you may want to create your init script. Tango provides starter scripts for TangoDB (and also for the Starter device) only for Tango package for Ubuntu (e.g. not available if you build Tango from source). In the script directory of this project you find some example starter scripts for Ubuntu. Place them in the /etc/init.d directory under 755 permissions and enable services to automatically start at boot.    

**NB: Make sure you have set TANGO_HOST variable and configured Tango access to mysql (user & pass)**

## **2. Configuring the control system**
After compiling the project, a series of Tango device server executables will be created in the binary directory. You need to register and configure them in the TangoDB before starting up the control system. You can do it manually or using a python script provided in the scripts directory. 

### **Manual configuration**
For manual device configuration follow these steps:
1. Open the Tango jive utility (named jive in the Tango binary dir)  
2. Start the device server you want to register and give it a name and a temporary log level.   
For example in your system prompt type:  
`$ ElementLogger 1 -v1`  
to start the ElementLogger device server with an instance of "1" and an INFO log level. 
3. Register the server in Jive for example using the provided wizard. You will be prompted to insert the device name and the values of the device properties.
4. Once created the device, you must ensure that all device properties are present in the DB and in case some is missing add it manually in Jive
5. If needed define device and/or attribute aliases in Jive

### **Configuration from script**
Perhaps you may get bored to do device configuration manually. I did too! You can use a python script to configure your device programmatically using PyTango API. A sample script, named `init_devices`, is provided in the scripts directory of the repository. It does the following:  

1. Parse a XML configuration file according to a given XSD schema containing needed device information (e.g. name, alias, device properties)
2. Create device in TangoDB if not existing
3. Create and set device properties in DB
4. Define device aliases specified in the configuration file

You find sample configuration files for each Tango device and a master configuration file in the config directory of the repository. The XML schema file is also found in the config directory. To execute the configuration script do the following:

`$ python init_devices.py -i DevConfig.xml -s DevConfig.xsd`  

NB: For the script to work you need to have these python modules installed and specified in your `$PYTHON_PATH` (in case you have installed as user):

- `PyTango`
- `lxml`  

The other modules imported should be already present in your python distribution. 

## **3. Starting up the control system**
*FILL ME!*

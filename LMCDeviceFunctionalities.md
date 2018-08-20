# **LMCDevice: a base Tango device for DSH.LMC**
It is convenient to group common functionalities needed by all DSH.LMC Tango devices in a unique mother device. We named it LMCDevice.   
Here are the functionalities implemented in the LMCDevice that you can use in derived Tango devices:

[1. Standardized Logging](#1-standardized-logging)   
[2. Dynamic attribute management](#2-dynamic-attribute-management)   
[3. Attribute state machine rules](#3-attribute-allowed-transition-rules)   
[4. Command allowed attribute rules](#4-command-allowed-attribute-rules)   
[5. Proxy helper utilities](#5-device-proxy-utilities)   
[6. Task management](#6-task-management)      
[7. Event handling](#7-event-handling)       
[8. Formula attributes](#8-formula-attributes)     
    
We describe each one with more detail in the following sections.

## **1. Standardized Logging**##
This includes: 

- Logging to a syslog target 
- Logging patterns defined in the SKA Logging Guidelines

See more details in the [Logging guidelines section](Logging guidelines).

## **2. Dynamic attribute management**##
Creation and management of dynamic Tango attributes is a useful feature for LMC scopes (to support attr rules, alarm/rolled-up attributes, etc).
Dynamic attributes can be added to a C++ Tango device as described in the [Howto: Adding dynamic attributes](http://www.tango-controls.org/resources/howto/how-add-dynamic-attributes-device-class/) section of Tango website. We experimented with this approach and found it is not very flexible. Better results can be obtained with the `yat4tango::DynamicAttributeManager` of the [YAT4Tango](http://www2.synchrotron-soleil.fr/controle/docs/yat4tango/yat4tango_html/index.html) library.

We implemented in the LMCDevice a number of functionalities for dynamic attributes, listed in the following:

- Functions to create dynamic standard (scalar/spectrum) and forwarded attributes in the device on the basis of configuration info parsed from a XML file
- Functions to set and get dynamic attribute value by attribute name
- ...

### *2.1 Creation of dynamic attributes*
To add dynamic attributes in your inherited device you can use the `Utils_ns::DeviceAttr` class (a container to keep all info needed to create the attribute, like properties, event configuration, etc) and write something like:

```c++
//Create a Tango attr (in this case a spectrum string READ attr with max size 2) 
Tango::Attr* attr= new Tango::SpectrumAttr(attr_name.c_str(),Tango::DEV_STRING,Tango::READ,2,Tango::OPERATOR);   
attr->set_polling_period(...);//set polling (suggested)   

//Create attr properties   
Tango::MultiAttrProp<Tango::DevString>* prop= new Tango::MultiAttrProp<Tango::DevString>;    
prop->event_period= ...;//set periodic event period`   
//prop->...= ...;//set other props

//Create a DeviceAttr class`    
Utils_ns::DeviceAttr* device_attr= new DeviceAttrImpl<Tango::DevString>(attr,prop);   
device_attr->SetPolled(true);//will enable polling    

//Mainly for randomization, in this case just set an empty string as init value
device_attr->SetGeneratorModel( new AttrConstModel<std::string>(std::string()) );    

//Add dynamic attribute in manager and initialize properties and init value
//First template type is for attr data type 
//Second template type is for MultiAttrProp (Tango uses Tango::DevString)
try {	
  CreateAndInitDynAttr<std::string,Tango::DevString>(device_attr);
}
catch(...) {}
```
**NB: Supported attribute formats are SCALAR, SPECTRUM and FORWARDED. No image attribute (we probably don't need them in LMC). Supported attribute data types are DevDouble/DevFloat/DevLong/DevShort/DevEnum/DevString/DevBoolean. DevState will be added. Other types can be added if needed.**    

The class Utils_ns::DeviceAttr is used only to store the info and properties of the attribute to be generated and the initial value. The attribute read/write value that can be set and read are instead defined in the `Utils_ns::AttrData` class accessible from the `yat4tango::DynamicAttributeManager`.
If you want to create dynamic attributes at device startup you should do it inside the device method `add_dynamic_attributes()` present in each Tango device  skeleton generated with Pogo. For example if you want to add attributes specified in a XML config file in your device inherited from LMCDevice (named here "MyDerivedDevice") do the following:
       

*  Write a XML configuration file. Then set your device's properties `EnableConfigFromFile` and `ConfigFile` respectively to true and to the xml configuration filename (full path or simply the file name provided that you have set the environment variable `$DSHLMC_CONFIG` to the path where your config file is found).
There are sample config files places in the `config` directory. An attribute to be generated has typically this configuration (the example is for a float scalar read attr named rxs123_supplyCurrent):   
    ``` xml
    <Attribute name = "rxs123_supplyCurrent" alias="rxs123_supplyCurrent">   
      <Description> Major component supply curren </Description>   
      <DataType> FLOAT </DataType>   
      <DataFormat> SCALAR </DataFormat>    
      <RWType> READ </RWType>	 
      <Unit> mA </Unit>   
     
      <ValueRange>    
        <MinValue> 150 </MinValue>   
        <MaxValue> 400 </MaxValue>    
        <MinWarning> 150 </MinWarning>    
        <MaxWarning> 400 </MaxWarning>    
        <MinAlarm> 100 </MinAlarm>   
        <MaxAlarm> 600 </MaxAlarm>   
      </ValueRange>    
					
      <Polling>   
        <Period> 1000 </Period>    
      </Polling>			
      <Events>   
        <PeriodicEvent>   
          <Period> 1000 </Period>    
        </PeriodicEvent>    
        <ArchiveEvent>    
          <Period> 1000 </Period>    
        </ArchiveEvent>	 
      </Events>    
			
      <Value>    
        <InitValue> 275 </InitValue>     
      </Value>   
    </Attribute>   
    ```    

*  Put this code in your add_dynamic_attributes() method to read and parse the xml config file and create all dynamic attributes in the device.
    ``` c++
    void MyDerivedDevice::add_dynamic_attributes()  
    {     
      /*----- PROTECTED REGION ID(MyDerivedDevice::add_dynamic_attributes) ENABLED START -----*/ 
      //Add dynamic attributes from XML config file
      AddDynAttrs();//error handling omitted here
	
      //Other stuff 
      //...

      /*----- PROTECTED REGION END -----*/	//	DishMonitor::add_dynamic_attributes
    }
    ```    

That's it, see next sections to know more about dynamic attribute removal/clearup and setting/getting operations.

### *2.2 Clearup of dynamic attributes*
When the device shutdown and it is destroyed, the yat4tango dynamic attribute manager is deleted and the dynamic attributes added removed. You have two possibilities, keep or not attribute properties in the TangoDB. In the latter case no trace of the dynamic attributes is left on device. To enable/disable dynamic attribute property cleanup you can use the boolean LMCDevice property `EnableDynAttrCleanup`.  
A special case are memorized dynamic attributes that are persisted after device shutdown.   

The yat4tango library is at present not fully compatible with native Tango dynamic attribute management. Dynamic attribute cleanup methods conflict each other. To solve the issue add the following code to the one automatically generated by Pogo in your `MyDerivedDeviceClass.cpp`:   

``` c++
void MyDerivedDeviceClass::device_factory(const Tango::DevVarStringArray *devlist_ptr)
{
   /*----- PROTECTED REGION ID(MyDerivedDeviceClass::device_factory_before) ENABLED START -----*/
   	
   /*----- PROTECTED REGION END -----*/	//	MyDerivedDeviceClass::device_factory_before
  //	Create devices and add it into the device list
  for (unsigned long i=0 ; i<devlist_ptr->length() ; i++)
  {
     cout4 << "Device name : " << (*devlist_ptr)[i].in() << endl;
     device_list.push_back(new MyDerivedDevice(this, (*devlist_ptr)[i]));
  }

  //	Manage dynamic attributes if any
  erase_dynamic_attributes(devlist_ptr, get_class_attr()->get_attr_list());

  //	Export devices to the outside world
  for (unsigned long i=1 ; i<=devlist_ptr->length() ; i++)
  {
      // Add dynamic attributes if any
     MyDerivedDevice *dev = static_cast<MyDerivedDevice *>(device_list[device_list.size()-i]);

     //*************  ADDED CODE ********************************
     //## Remove attributes from dam and device (if enabled)    
     if(dev->EraseDynAttrManager()<0){    
        __ERROR_LOG(dev,"Failed to cleanup dyn attr manager...");    
        continue;    
     }	 
     //*************************************************************

    dev->add_dynamic_attributes();    
    dev->add_dynamic_commands();    

   //...
```
**NB: Note that whenever the device code is regenerated by Pogo the highlighted change is overwritten...annoying yes! You need to put the code again in that case.**

### *2.3 Setting and getting dynamic attribute values*
Templated methods are provided in the LMCDevice (usable by inherited devices) to set and get dynamic attributes by attribute name.   
To get access to the value currently stored in a dynamic attribute (with name 'attr_name') and put it to 'attr_value' you can do the following (example for a Tango::DevShort dyn attr):

``` c++
Tango::DevShort attr_value;
if( GetDynAttrValue(attr_value, attr_name)<0 )
{
   //Error handling
   //...
}
```
   
To set a value 'attr_value' in a dynamic attribute you can do the following (example for a Tango::DevShort dyn attr):
   
``` c++
Tango::DevShort attr_value= 3;
Tango::AttrQuality attr_quality= Tango::ATTR_INVALID;//by default is ATTR_VALID if not given
bool emit_event= true;//by default is true if not given
if( SetDynAttrValue(attr_value,attr_name,attr_quality,emit_event)<0) {
{
   //Error handling
   //...
}
```
For dynamic attributes with transition rules defined (see section below) you can use the following method to set a value and internally check if the value
to be set is allowed according to the previous value set and transition rules registered: 
 
``` cxx
Tango::DevShort attr_value= 3;   
Tango::DevShort attr_value_fallback= 2;//if transition is forbidden the value is set to this fallback value   
Tango::AttrQuality attr_quality= Tango::ATTR_INVALID;//by default is ATTR_VALID if not given     
bool emit_event= true;//by default is true if not given     
if( SetSMDynAttrValue(attr_value,attr_name, &attr_value_fallback, attr_quality, emit_event)<0)   
{
   //Error handling
   //...
}
```
### *2.4 Dynamic attribute randomization*
For emulator devices we implemented functions allowing to randomize dynamic attributes according to some generator models specified in the XML configuration file. Supported generator models are currently:   

*  **Uniform**: for DevFloat, DevDouble, DevShort, DevLong, DevBoolean attrs
*  **Gaussian**: for DevFloat, DevDouble, DevShort, DevLong attrs
*  **Discrete**: for DevEnum attrs   

To specify a randomization model you can do the following in the XML configuration (example for a truncated gaussian model):

``` xml
<Attribute name = "rxs123_supplyVoltage" alias="rxs123_supplyVoltage">    
   <!-- ... -->   
   <Value>
      <InitValue> 7 </InitValue>   
      <Randomize>   
         <GausRandomModel>   
	    <GausMean> 7 </GausMean>   
	    <GausSigma> 0.5 </GausSigma>   
	    <Min> 5 </Min>   
	    <Max> 9 </Max>    
	 </GausRandomModel>   
      </Randomize>   
  </Value>   
</Attribute>   
```

Besides configuration options you must set the `DynAttrRandomize` device property to 'true' to enable attribute randomization. The randomization process is executed by the `RandomizeDynAttrs` device command. This command is set as polled (default polling time 3 s) and you can change the polling period to the desired.

## **3. Attribute allowed transition rules**
Requiring attributes to adhere to established transition rules or state machines is a recurrent task particularly for Tango::DevEnum and Tango::DevState attributes. Tango does not provide a builtin mechanism to impose allowed attribute transitions in device. We implemented such functionality in the LMCDevice.     
To define an attribute rule you must register it in device using the provided macro shown below:

``` c++
//Example showing a transition rule defined for an enum attribute 'rx_mode'
//The rule is read as: "When rx_mode is in STARTUP it is allowed to be set only to STARTUP or STANDBY-LP, not to other values
_REGISTER_ATTR_RULE(std::string,"rx_mode","STARTUP",("STARTUP","STANDBY-LP"));
```  
You may ask "where should I register attribute rules in my device?". We provided a virtual method in the LMCDevice named `int LMCDevice::InitCmdAttrStateMachine()` that you must override in your derived device to add the attribute rules (also for command rules as described in next section). Then call this method inside the `add_dynamic_attributes()` of your device, just after creation of dynamic attributes, as shown below:

``` c++
void MyDerivedDevice::add_dynamic_attributes()
{
   /Add dynamic attributes from config file 
   if(AddDynAttrs()<0){
      //Error handling here
      //...
   }

  //Configure state machine for cmd & attrs
  if(InitCmdAttrStateMachine()<0){
     //Error handling here
     //....
  }

  //...
}

int MyDerivedDevice::InitCmdAttrStateMachine()
{
    //Define my rules here     
   _REGISTER_ATTR_RULE(std::string,"rx_mode","STARTUP",("STARTUP","STANDBY-LP"));     
   //...   
}
```
These are the steps to be done for manual registration of attribute rules. We will add functions to automatically register rules parsed from the XML configuration file.
Once you have registered the rule you can use the `SetSMDynAttrValue` when setting an attribute value. The method internally checks for rules attached to the attribute and prevents you to set values that would break the rules returning a failure to caller.

## **4. Command allowed attribute rules**
Command allowed rules are currently defined in Tango only using the device State attribute as information. For this you just need to add states to the device and configure the State Machine in Pogo. Pogo automatically generate for each command XXX a `is_XXX_allowed(TANGO_UNUSED(const CORBA::Any &any))` method in your `XXXStateMachine.cc` file with State rule checked. We proceeded similarly to the case of attribute rules described above to define command allowed rules for whatever attribute type (see list of supported types above) in your device. **Note that only scalar attributes are supported in command rules.**    

First thing to do is register a command rule in the `InitCmdAttrStateMachine` method, for example:

``` c++
int MyDerivedDevice::InitCmdAttrStateMachine()
{
   //The rule requires that the ConfigureBand command can be inkoved only when rx_mode attribute is in DATA-CAPTURE/MAINTENANCE/STANDBY-FP
   _REGISTER_CMD_RULE(std::string,"ConfigureBand","rx_mode",("DATA-CAPTURE","MAINTENANCE","STANDBY-FP"));

  //The rule requires that the ConfigureBand can be inkoved only when b1_capabilityState attribute is in STANDBY/OPERATE
  _REGISTER_CMD_RULE(std::string,"ConfigureBand","b1_capabilityState",("STANDBY","OPERATE"));

  //...
}
```

Once you have registered the rules you can use the `IsCmdAllowed(std::string cmd_name,bool check_cmd)` method in your command or inside the  `is_XXX_allowed` method to check if command is allowed or not. For example:

``` c++
bool MyDerivedDevice::is_MyCmd_allowed(TANGO_UNUSED(const CORBA::Any &any))
{
   try {
      IsCmdAllowed(__FUNCTION__, false);
   }
   catch(Tango::DevFailed& e){
      throw;
   }

   //...
}
```

## **5. Device proxy utilities** ##
A number of proxy functionalities are provided by the `TangoProxyManager` class, listed in the following subsections.

### *5.1 Proxy registration*
To add a proxy in your device server you need to register it in the `TangoProxyManager` class. You have difference possibilities:

* *Manual registration*: In your device class (derived from LMCDevice) override the `int RegisterProxies()` virtual method provided in the `LMCDevice` and use the `_REGISTER_PROXY(<proxy_name>)` method. The example below registers a proxy (`mid_dish_0001/rx/controller`) in a device `MyDevice`:    
    ``` c++
    int MyDevice::RegisterProxies()
    {
    
      //...
      _REGISTER_PROXY("tango:://localhost:10000/mid_dish_0001/rx/controller");
      //...
       
      return 0;
    }
    ```   
* *Registration from properties*:  You can also specify proxies to be registered in the `ProxyDevices` string list property. Proxies listed in the property will be automatically registered at device startup right before the `RegisterProxies` method seen before is executed.  
* *Automated registration for formula attributes*: As discussed in the next section proxy registration is also needed for formula attributes. Proxies involved in the formula definition are automatically registered in the device.

**NB: You must always use FQDN to specify proxy names in all the discussed cases.**    

You can unregister a proxy from the device using the corresponding device method `_UNREGISTER_PROXY(proxy_name`). Both register and unregister methods use internally the `TangoProxyManager` class methods: `Register(proxy_name,monitoring_timeout)`/`UnregisterProxy(proxy_name)`.
Once you have registered a proxy you can retrieve it from the collection, using the `TangoProxyManager` method `Tango::DeviceProxy* FindProxy(proxy_name)`, and use all the standard Tango client methods.     

You may ask. What if my proxy registration fails? Well it can fail because proxy is offline at the moment of registration or because proxy is not existing (e.g. you have made a mistake in the proxy name) or not exported in DB. In the first case no error is thrown, proxy is inserted in the list and initialization is periodically performed again by the polled command `InitializeDevProxies`. Note that probably this step is not needed because the Tango core automatically tries to reconnect to a proxy device. However this is not the case for event subscriptions. Event subscriptions fail if proxy is offline and are never performed again. For this reason this command also periodically retries to subscribe to proxy events. If event subscription succeeded the subscriptions is not repeated and the Tango core automatically monitors the event channel via heartbeats.  

### *5.2 Proxy monitor*    
If you enable the device property `EnableProxyMonitoring` you have proxy monitoring functionalities, that is a dynamic attribute with name `proxyRunStatus_<proxy_name>` is created for each registered proxy to hold the run status of the proxy. The latter is monitored with an additional thread (see class (`ProxyMonitorTask`) created in the device that periodically ping the proxy and get basic information from it (e.g. State, Status, ping instantaneous and averaged time, time elapsed in current run status) if it is responding. In this case proxy run status is set to `ONLINE`. When proxy is not responding the run status is set to `SOFT-OFFLINE`. If downtime persists for more than a configurable timeout interval proxy the run status is switched to `HARD-OFFLINE`. 
This is useful because you can push events on downtime, catch them on other devices and react as desired. An example of this mechanism is present in attribute formula calculation in which whenever proxies involved in the evaluation formula go offline the attribute value is switched to a safe configurable value 
and corresponding attribute quality switched to `Tango::ATTR_INVALID`.
   
Proxy monitoring can be configured using the following device properties:

* `EnableProxyMonitoring`: Enable/disable proxy monitoring in device   
* `ProxyMonitoringPeriod`: Period (in ms) used to monitor registered proxies      
* `ProxyTimeoout`: Timeout (in s) after which a non responding proxy device is marked as down (in hard state)     
* `ProxyStatusAttrPollPeriod`: Polling period (in ms) for proxy status dynamic attributes  
* `ProxyStatusAttrPeriodicEventPeriod`: Periodic event period (in ms) for proxy status attributes 
* `ProxyStatusAttrArchiveEventPeriod`: Archive event period (in ms) for proxy status attributes

To monitor a proxy and get its run status inside the device you can use the `TangoProxyManager` method `MonitorProxy(proxy_name,&proxy_info)`. This is for example used in the `ProxyMonitorTask` class (not used at the moment) or in the `MonitorProxies()` device method. 

### *5.3 Event subscription utilities*     
Another useful feature is subscription to proxy events. Similarly to what discussed for proxy registration you can register event subscriptions in your device in different ways:

* *Manual registration*: In your device class (derived from LMCDevice) override the `int RegisterEventSubscriptions()` virtual method provided in the `LMCDevice` and use the `_REGISTER_EVT_SUBSCRIPTIONS(<proxy_name>,<attr_name>,<evt_types>)` method. The example below registers in a device `MyDevice` subscriptions to periodic/change/user events for attribute `rx_mode` in proxy (`mid_dish_0001/rx/controller`):    
    ``` c++
    int MyDevice::RegisterEventSubscriptions()
    {
     
      //...
      std::string proxy_name("tango:://localhost:10000/mid_dish_0001/rx/controller");
      _REGISTER_EVT_SUBSCRIPTIONS(proxy_name,"rx_mode",{Tango::CHANGE_EVENT,Tango::PERIODIC_EVENT,Tango::USER_EVENT});
      //...
      
      return 0;
    }
    ```    
* *Registration from properties*:  You can also specify proxies to be registered in the `EventSubscriptions` string list property. All events listed in the property will be automatically registered at device startup right before the `RegisterEventSubscriptions` method seen before is executed. You must follow this format to define the list:
    ``` c++
    [0]= Full attribute name 1 (e.g. "tango:://localhost:10000/mid_dish_0001/rx/controller/rx_mode")
    [1]= Event type 1 (e.g. "change", "periodic", "user", ...)
    ...
    [N-1]= Full attribute name N
    [N]= Event type N 
    ```    

* *Automated registration for formula attributes*: As discussed in the next section event registration is also needed for formula attributes. Events involved in the formula definition are automatically registered in the device.

**NB: You must always use FQDN to specify full event names (proxy+attr name) in all the discussed cases.**    

Event subscription info are stored in the `EvtSubscriptionData` class and can be managed via the `TangoProxyManager`. If event subscription is successful (e.g. proxy is online) the registered events are received and processed in a dedicated thread by the `EventCallBack` class. The functionalities implemented for event processing are described in the [Event handling](#6-event-handling) section.    
If event subscription fails (e.g. proxy offline) the device will retry it on a periodical basis in the polled command `InitDevProxies`.

## **6. Task management**
According to requirements LMC should support execution of commands (or of sequence of commands) at deferred times (e.g. with a specified time delay wrt to invocation time) or at given timestamp with timeout specification. This functionality is currently not provided by Tango which only supports command execution as soon as they are called. Furthermore there is no builtin concepts allowing to implement sequence of operations or a mechanism to prioritize tasks. The yat4tango library partially provides these functionalities: the user has to implement a yat4tango::DeviceTask per each task and stimulate task activation with a given message posted from device commands. Periodic and timeout actions are also supported.    
To better fulfill our use cases we implemented task management functions in the `LMCDevice`.    

TO BE CONTINUED...

## **7. Event handling**       
A useful feature for DSH.LMC scopes is triggering callback commands to react on given registered events. For example according to given requirements we want to be able to execute actions on events like power cut, communication loss from TM or sub-elements, startup failures. Further we want also to handle events as soon as received as well as with a time delay (deferred handling). The latter situation occurs for the power cut event in which, by requirements, we are requested to set Single Pixel Feed (SPF) sub-element with a delay of 30 seconds to prevent unnecessary disruption in case power is restored soon.    

To this aim we implemented an event handler registration feature and a priority queue mechanism to execute handler commands at desired timestamps or delay with respect to event receipt. Each registered handler task can be given a priority level (LOW, MEDIUM, HIGH) and an execution delay (0 means 'executed immediately'). When the event is received the task is pushed in the queue according to priority and activation timestamp and inserted also in a monitoring task list for monitoring purposes. A dedicated thread (the `TaskThread` class) pops the top task from the queue, encode its data (arguments, timestamp, etc) in a JSON string and execute the handler command with json string as argument. Popped tasks are consumed and therefore removed from the queue. The queue can be filled up to a maximum and configurable number of tasks. When quota is reached (i.e. the queue is full) no tasks can be added in the queue and therefore events are not handled. We will add a `taskQueueFull` attribute that can be subscribed by the AlarmSystem to notify of the fault.    

Tasks (both queued, running and completed) are maintained in a monitoring list up to a maximum configurable number. Completed tasks, older than a configurable time interval, are periodically removed from this historical lists.   

To register an event handler you must perform the following steps:

1. Register the event (already described in previous section)
2. Create an handler command in your device to be executed on event receipt. **Handler commands must have a string attribute.** For example:   
    ``` c++
    void MyDevice::my_cmd_handler(Tango::DevString argin)
    {
      //...
      // Add your own code
      yat::Time now;
      now.set_current();
      
      //Extract argin encoded data to TaskData
      std::string argin_json_str(argin);
      Utils_ns::TaskData taskData;
      if(Utils_ns::TaskUtils::ParseFromJsonString(taskData,this,argin_json_str)<0) {
        //Error handling: throw exception
        //...
      }
      
      //Set task to RUNNING
      m_taskManager->SetTaskStatus(taskData.id,taskData.name,Utils_ns::Task::eRUNNING);
      _DEBUG_LOG("Executing test cmd handler @ time="<<now.to_ISO8601()<<", cmd="<<taskData.name<<", id="<<taskData.id<<", has_data? "<<taskData.has_data);	
     
     //If has data extract them. In this case event data is a DevShort.
     Tango::DevShort event_data;
     if(taskData.has_data && taskData.GetData<Tango::DevShort>(event_data)<0) {
        //Set task status to FAILED
        m_taskManager->SetTaskStatus(taskData.id,taskData.name,Utils_ns::Task::eFAILED); 
          
        //Error handling: throw exception
        //...
      }
      
      //Execute task handler logic with extracted data
      //...
      //...
     
      //Set task status to COMPLETED
      m_taskManager->SetTaskStatus(taskData.id,taskData.name,Utils_ns::Task::eCOMPLETED);
    }
    ```

    **NB: You should avoid handler commands lasting long times, because the next task in the queue will wait for previous task completion to execute. In this case inside your handler command use an asynchronous request mechanism or pass task load to another thread.**    

3. Register an event handler. You can do it in different ways:
    * *Manual registration*: In your device class (derived from LMCDevice) override the `int RegisterEventHandlers()` virtual method provided in the `LMCDevice` and use the `_REGISTER_EVT_HANDLERS(<proxy_name>,<attr_name>,<evt_type>,<evt_handlers>,<exec_delay>,<priority>)` method. The example below registers in a device `MyDevice` an handler command `MyHandlerCmd` to change event for attribute `rx_mode` in proxy (`mid_dish_0001/rx/controller`):    

    ``` c++
    int MyDevice::RegisterEventHandlers(){
    
      //...
      std::string proxy_name("tango:://localhost:10000/mid_dish_0001/rx/controller");
      long int executionDelay= 10000;//in ms
      int priority= Utils_ns::Task::eMEDIUM_PRIORITY;
      _REGISTER_EVT_HANDLERS(proxy_name,"rx_mode",Tango::CHANGE_EVENT, {"MyHandlerCmd"}, executionDelay,int priority);
      
      //...
      return 0;
      
    }//close RegisterEventHandlers()
    ```     
  * *Registration from properties*:  You can also specify proxies to be registered in the `EventHandlers` string list property. You must follow this format in the list:

     ``` c++
    [0]= Full attribute name 1 (e.g. "tango:://localhost:10000/mid_dish_0001/rx/controller/rx_mode")
    [1]= Event type 1 (e.g. "change", "periodic", "user", ...)
    [2]= Command handler name 1 (e,g, "MyHandlerCmd")
    [3]= Delay time in ms (0 means no delay)
    [4]= Priority (0=LOW, 1=MEDIUM, 2=HIGH)
    ...
    [N-4]= Full attribute name N
    [N-3]= Event type N
    [N-2]= Command handler name N
    [N-1]= Delay time in ms
    [N]= Priority N 
    ```

## **8. Formula attributes**  
Another useful monitoring feature is creating attributes in a device and setting their value at runtime using a mathematical expression containing one or more attributes defined in different devices. Tango community has a similar device providing this functionality, named [`FormulaConf`](https://github.com/ELETTRA-SincrotroneTrieste/formulaconf.git), based on Boost spirit math parser. We experimented with `Formulaconf` device and found the following points of further extensions/issues:

- Commands to get formula data values missing (will be needed for the Alarm System)    
- Complex formulas are not easily configurable and human-readable   
- Using the native dynamic attribute data. We are using yat4tango for dynamic attribute management.
- Not clear how dealing with one or more proxy offline in formula is done    
- Limited data types for formula attributes    

Given the above points we experimented with a fresh implementation based on the simple [`Exprtk`](https://github.com/ArashPartow/exprtk.git) expression parsing library and taking advantage of the dynamic attribute functions already implemented. 

To add a formula attribute in device you can just add few options containing formula expression and var info to the attribute XML configuration. The following example illustrates how to configure a State formula attribute, named `dish_state_test` here:  
     
```` xml
<Attribute name = "dish_state_test" alias="dish_state_test">
    <Description> Dish rolled-up state (for testing) </Description>
    <DataType> STATE </DataType>
    <DataFormat> SCALAR </DataFormat> 
    <RWType> READ </RWType>	
    <Polling> 
      <Period> 5000 </Period>
    </Polling>
    <Events>
      <PushEvent> </PushEvent>
      <PeriodicEvent>
         <Period> 5000 </Period>
      </PeriodicEvent>
      <ArchiveEvent>
        <Period> 5000 </Period>
      </ArchiveEvent>
    </Events>
    <Value>
      <InitValue> UNKNOWN </InitValue> <!-- NB: This is used as init value when attribute is created in device -->
      <SafeValue> UNKNOWN </SafeValue> <!-- NB: This is used as safe value when formula proxies go hard offline -->
    </Value>

   <!-- Formula options are here -->		
   <AttrFormula>
      <Expression> 
        if( rx==UNKNOWN and spf==UNKNOWN and ds==UNKNOWN) {
          res:= UNKNOWN;
          return [0];
        };
        if( rx==INIT and spf==INIT and ds==INIT) {
          res:= INIT;
          return [0];
        };
        return [-1];
      </Expression>

      <FormulaVars>
        
        <FormulaVar>
          <Label> rx </Label>	
          <Value> tango://localhost:10000/mid_dish_0001/rx/controller/rx_state_test </Value>
          <InitDataValue> UNKNOWN </InitDataValue> 
          <ExpDataType> STATE </ExpDataType>
          <ExpDataFormat> SCALAR </ExpDataFormat>
        </FormulaVar>
        
       <FormulaVar>
          <Label> spf </Label>	
          <Value> tango://localhost:10000/mid_dish_0001/spf/controller/spf_state_test </Value>
          <InitDataValue> UNKNOWN </InitDataValue> 
          <ExpDataType> STATE </ExpDataType>
          <ExpDataFormat> SCALAR </ExpDataFormat>
        </FormulaVar>
        
        <FormulaVar>
          <Label> ds </Label>	
          <Value> tango://localhost:10000/mid_dish_0001/elt/ds_manager/ds_state_test </Value>
          <InitDataValue> UNKNOWN </InitDataValue>
          <ExpDataType> STATE </ExpDataType>
          <ExpDataFormat> SCALAR </ExpDataFormat>
        </FormulaVar>		
      
      </FormulaVars>

      <EvaluationMode>
        <Value> CHANGE </Value>
        <Value> PERIODIC </Value>
        <Value> USER </Value>
      </EvaluationMode>
    </AttrFormula>
			
</Attribute>
````    

We describe each configuration field in the following:

* `<Expression>` tag: Specify here your math formula or code expression to be evaluated, following the `Exprtk` library rules (see https://github.com/ArashPartow/exprtk) and the rules defined below.       
* `<EvaluationMode>` tag: Specify here how the formula should be evaluated. For example `PERIODIC` means formula evaluated each time a periodic event for the formula attribute vars is received.   
* `<FormulaVars>` tag: Specify here the variables to be used in the formula each enclosed in a `<FormulaVar>` tag. For each variable specify the following fields:    
      * `<Label>` tag: alias name to be used in the formula. You must use the label value inside your expression text;        
      * `<Value>` tag: variable value which can be a full remote attribute name or a local attribute name. If you want to use quality factor instead of the attribute value you must postpend a `.quality` to the attribute name (remote or local);     
      * `<InitDataValue>` tag: Initial value to be used for this formula attr. Typically used at the beginning when events are not received from all formula attributes.    
      * `<ExpDataType>` tag: Expected data type (e.g. ENUM/FLOAT/...) for formula var remote attributes. This is used when formula is initialized (at device startup) to create the correct attribute type expected.    
      * `<ExpDataFormat>` tag: Expected data format (e.g. SCALAR/SPECTRUM) for formula var remote attributes. This is used when formula is initialized (at device startup) to create the correct attribute format expected.  
      * `<ExpDataSize>` tag: Expected data size (only for SPECTRUM formula va attributes).   

To define a formula expression you must conform to these rules:

1. Adhere to `Exprtk` library rules (see https://github.com/ArashPartow/exprtk) when defining the math expression:   
    * A variable is defined with `:=`, for example `x:=5` set a variable x to 5 in the expression;    
    * String variables (e.g. Tango::DevString attributes) are to be set with value enclosed in `''`, for example `x:= 'UNKNOWN'`;
    * Enum variables (e.g. Tango::DevEnum) are mapped as string, for example `x:= 'RUNNING'` set a Tango::DevEnum variable to its RUNNING label;    
    * Tango::DevState attributes are mapped as integers and are to be specified as reserved string symbols, for example `x:= UNKNOWN` set a Tango::DevState variable x to Tango::UNKNOWN. NB: Note that we did not enclose value in `' '`. These are to be used for string and enum attributes.   
    * Pay attention to `;` and `{ }` when closing and terminating if-else if-else statements. If not specified correctly the formula parsing will fail. 
2. **The formula is always evaluated as a `double` type, but note that the formula output value is not used at all. What is used to set the value of the formula attribute is the value of the `res` variable. You must always set a `res` variable in your math expression otherwise parsing will fail (check!)**.    
3. Spectrum numeric formula attributes can be set by setting the `res` variable elements, for example `res[0]:=4; res[1]:=5`. You can use also loop statements as described in the library usage guide.     
4. Spectrum string formula attributes are not natively supported by the Exprtk library. You must specify array elements not with the `[ ]` operator but with a `_[index]` subfix. For example `res_0:= 4; res_1:= x_3` set the first element to 4 and the second element to the 4th element of the variable x (which is a spectrum string attribute);     
5. To use math symbols `<` and `>` in your formula you must use the corresponding XML escape sequences: `&lt`, `&gt`;          

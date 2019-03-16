# Connector

## Interface name
IMyShipConnector

## Parent
IMyFunctionalBlock

## Fields
|Type|Name|Description|
|:--|:--|:--|
|bool|ThrowOut||
|bool|CollectAll||
|~~bool~~|~~IsLocked~~||

## Actions

|Name|Description|
|:--|:--|
|OnOff|Toggle block On/Off|
|OnOff_On|Toggle block On|
|OnOff_Off|Toggle block Off|
|ThrowOut|Throw Out On/Off|
|CollectAll|Collect All On/Off|
|SwitchLock|Switch lock|

## Other properties

|Type|Name|Description|
|:--|:--|:--|
|MyShipConnectorStatus|Status|read only enum.<br>0 : Unconnected<br>1 : Connectable<br>2 : Connected|

## example

```
    public Program()
    {
        // The constructor, called only once every session and 
        // always before any other method is called. Use it to 
        // initialize your script.  
        //      
        // The constructor is optional and can be removed if not 
        // needed. 
    }

    public void Save()
    {
        // Called when the program needs to save its state. Use 
        // this method to save your state to the Storage field 
        // or some other means.  
        //  
        // This method is optional and can be removed if not 
        // needed.
    }

    public void Main(string argument)
    {
        // The main entry point of the script, invoked every time 
        // one of the programmable block's Run actions are invoked. 
        //  
        // The method itself is required, but the argument above 
        // can be removed if not needed.

        List<IMyTerminalBlock> list = new List<IMyTerminalBlock>();  
 
        GridTerminalSystem.GetBlocksOfType<IMyShipConnector>(list);
         
        if (list.Count <= 0)        
        {             
            return;        
        }
        IMyShipConnector connector = (IMyShipConnector)list[0]; 

        Echo(connector.Status.ToString());
    }
```
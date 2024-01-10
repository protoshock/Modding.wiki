# Custom Script Example:
```csharp
using UnityEngine;
using System.Collections;
using System.Collections.Generic;
using BracketProto.Modding;


[RequireComponent(typeof(SocketView))]
[RequireComponent(typeof(rpcsender))]
public class ModClassName : CustomMod{
  public void ModStart(){
    //your start function
  }
  void Update(){
    //your update function
  }
  public void ReceiveModRPC(ModRPC RPC){
    //receiving RPCs
  }
  public void onplayerspawn(){
    //called on player join
  }
}
```
 
# RPCs (Networked Events)
## Sending Data
To send a modded RPC, use:
``SendModRPC(string sender, ModRPC rpc)``
 
in your script:

- `Sender` should be set to `socketviewid`, or the owner of another SocketView.
	- `socketviewid` is a variable that is able to be accessed when inheriting from `CustomMod`

#### **ModRPC** has the format of:
- `string modrpctype;` //Unique RPC identifier
- `string parameters;`  //Custom data (recommended in JSON format)
- `string target;` //Who will receives the RPC

## Targets
`"All"`: Sends to all SocketViews
`"Other"`: Sends to all SocketViews that is not the current owner
`"MasterClient"`: Only make the request be able to be received by the hosting player

## Receiving data
Use:
```csharp
  public void ReceiveModRPC(ModRPC RPC){
    /*
    Example usage:
            if (RPC.modrpctype == "syncmodpos" 
            && RPC.mod_rpc_sender == view.owner 
            && !hosting)
            {
                MoveParams moveParams =
                JsonUtility.FromJson<MoveParams>
                (RPC.parameters);

                NetworkPos = moveParams.pos;
                NetworkRot = moveParams.rot;
            }
    */ 
  }
```

To receive RPC data 

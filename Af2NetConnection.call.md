**Usage**  
`myConnection.call(contexr, remoteMethod [, resultBool, pN])`

**Parameters**    
`context` - An interface to global information about an application environment.  
`remoteMethod` - A parameter assigned to a callable object instance on the server.  
`resultBool` - A boolean value to specify if a `Af2NetConnection.onResult` event handler to be called on server return of the call. If you don’t need a result object, pass `false`.  
`pN` - Optional parameters to be passed to the specified method.

**Description**  
Method; invokes a command or method on the server. You must create a server-side function to define this method.

**Example**  
The following function checks for a message, sends it, then clears the local string.

`private void mySend() {`  
  `Af2Message msg = new Af2Message(this);`  
  `msg.name = "affluxis";`  
  `connection.call("message", false, msg);`  
  `msg = "";`  
`}`

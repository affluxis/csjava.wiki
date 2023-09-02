**Usage**  
`myConnection.onResult(info -> {`  
  `// Your code here`  
  `return null;`  
`});`

**Parameters**  
`info` - A parameter defined according to the result.

**Description**  
Event handler; invoked when a server responds with a message.

**Example**  
The following example writes data about the result of a server-to-client (return) call.

`connection.onResult(info -> {`  
  `Log.d("affluxis", "Application status.");`  
  `Log.d("affluxis", "Method: " + info.method);`  
  `Log.d("affluxis", "Application: " + info.application);`  
  `return null;`  
`});`

**See also**  
[Af2NetConnection.call](https://github.com/affluxis/af2_cscjava/wiki/Af2NetConnection.call), [Af2NetConnection.close](https://github.com/affluxis/af2_cscjava/wiki/Af2NetConnection.close), [Af2NetConnection.connect](https://github.com/affluxis/af2_cscjava/wiki/Af2NetConnection.connect), [Af2NetConnection.onStatus](https://github.com/affluxis/af2_cscjava/wiki/Af2NetConnection.onStatus)

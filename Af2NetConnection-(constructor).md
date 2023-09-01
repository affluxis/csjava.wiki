**Usage**  
`new Af2NetConnection(context)`

**Parameters**  
`context` - An interface to global information about an application environment.  

**Returns**  
A Af2NetConnection object.

**Description**  
`context` - An interface to global information about an application environment.  
Constructor; creates an object that can be used to connect to the server. After creating the Af2NetConnection object, use `Af2NetConnection.connect` to make the actual connection.

**Example**  
The following `doConnect()` function uses the Af2NetConnection constructor to create a new connection and connect to the server.

`private void doConnect() {`  
  `// Make a new connection object`  
  `connection = new Af2NetConnection(this);`  
  `// Get the name of the server from user input`  
  `// and assign it to a variable named myURL`  
  `myURL = serverName;`  
  `// Connect to the service`  
  `connection.connect(myURL + "/someApp/someInstance");`  
`}`

**See also**  
[Af2NetConnection.connect](https://github.com/affluxis/af2_cscjava/wiki/Af2NetConnection.connect)

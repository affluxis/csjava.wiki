**Usage**  
`activeCamera.name`

**Description**  
Read-only property; a string that specifies the name of the current camera, as returned by the camera hardware.

**Example**  
The following example displays the name of the default camera in the Log window.

`myCam = Af2Camera.get(this);`  
`Log.d("affluxis", "The camera name is: " + myCam.name);`

**See also**  
[Af2Camera.get](https://github.com/affluxis/af2_cscjava/wiki/Af2Camera.get), [Af2Camera.names](https://github.com/affluxis/af2_cscjava/wiki/Af2Camera.names)

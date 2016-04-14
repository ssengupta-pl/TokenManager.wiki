GeoServer needs to be configured to ensure the following:  
* the tokens are identified from incoming OGC requests   
* the tokens are validated against the TokenManager service  
* the username associated with the token exists in the user database that GeoServer has access to and has the appropriate role and permissions

The configurations are shown in the following diagram:

![GeoServer configurations](https://github.com/boundlessssengupta/TokenManager/blob/master/doc/images/Slide08.png)

The rationale behind this project was to allow a token-based access to the OGC services served by GeoServer. By default, GeoServer does not require clients of exposed OGC services to present an authentication/authorization token. However, the VWE team wanted to ensure that the access control mechanism to all OGC services was consistent with the access control mechanism associated with ESRI's REST API.

The overall architecture and where the TokenManager components fit in is showed in the following diagram:

![TokenManager Architecture](https://github.com/boundlessssengupta/TokenManager/blob/master/doc/images/Slide02.png)

A typical web application developed by USGS will interact with a server side application (shown as the proxy application in the diagram) also developed by USGS. The server side application is integrated with the authentication/identification server (shown as the green box termed Auth System) that is part of the USGS network. \[Ideally, the TokenManager component should be replaced with the Auth System but because that was not an option in this project, the 2 components reside independently without any intercommunication.\]
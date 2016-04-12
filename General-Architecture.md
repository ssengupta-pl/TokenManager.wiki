The rationale behind this project was to allow a token-based access to the OGC services served by GeoServer. By default, GeoServer does not require clients of exposed OGC services to present an authentication/authorization token. However, the VWE team wanted to ensure that the access control mechanism to all OGC services was consistent with the access control mechanism associated with ESRI's REST API.

The overall architecture and where the TokenManager components fit in is showed in the following diagram:

![TokenManager Architecture](https://github.com/boundlessssengupta/TokenManager/blob/master/doc/images/Slide02.png)
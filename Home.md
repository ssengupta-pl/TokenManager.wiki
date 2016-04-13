The rationale behind this project was to allow a token-based access to the OGC services served by GeoServer. By default, GeoServer does not require clients of exposed OGC services to present an authentication/authorization token. However, the VWE team wanted to ensure that the access control mechanism to all OGC services was consistent with the access control mechanism associated with ESRI's REST API.

This wiki contains information about each of the components making up the TokenManager project, including the design, implementation and deployment details.

TokenManager consists of the following components:  
   1. The TokenManager services that can be deployed collectively as a single W(eb) AR(chive) file in a web application container like Apache Tomcat  
   2. The TokenManager administrative GUI that can be deployed as a minified, S(ingle) P(age) A(pplication) in any web server like Apache HTTPD or nginx

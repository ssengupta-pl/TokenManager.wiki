![Login process](https://github.com/boundlessssengupta/TokenManager/blob/master/doc/images/Slide03.png)

When an end-user logs in to a USGS web application, the server side component for that application (the proxy application in our terminology) issues a request to the TokenManager component to generate a token. \[This request is in addition to the interactions with the USGS authentication system the proxy application is involved in.\] The following shows details of the request:

    POST http://<server>:<port>/tokens  
    {  
        "tokenValue":"usgs-1",  
        "environment": "http://localhost:8080/environments/usgsdev"  
    }  

Once the proxy application receives the token, it stores the token in-memory for the duration of the end-user session. Alternatively, the proxy application can send it back to the front end of the web application and the latter stores the token in the browser memory.

On logout, the proxy application should send a DELETE request to the TokenManager to delete the token.
Keymaker is a custom authentication implementation based on digest authentication. The reason for implementing 
a custom authentication solution is on problems with [[CORS]] and digest authentication:

1. The console uses asynchronous requests which by default do not include authentication information. So the first 
thing to be aware of is to set the `withCredentiuals` flag of the `XMLHttpRequest`. 

2. CORS does rely on preflighted requests to check if access to certain resources is granted. 
[According to the specification](http://www.google.com/url?q=http%3A%2F%2Fwww.w3.org%2FTR%2Fcors%2F%23cross-origin-request-with-preflight-0&sa=D&sntz=1&usg=AFQjCNGk_e1X3_O21_0rVunIg61momylEQ), these requests must not include authentication. Problems arise 
when the desired resource is protected. In this scenario the client (browser) would need to request and send the 
credentials as part of the preflighted request already. To address this, the server would need to accept unauthenticated 
preflight requests (HTTP Option). 

3. The required browser implementations to support the combination of CORS, `XmlHttpRequest` and digest authentication 
are quite different. This comes into play when the first unauthorized request is made and the browser should show the 
login dialog:

    - Chrome prevents basic authentication from a different origin as a phishing attack. There’s a command line option 
    to work around this, but that’s not an option for the described use case 
    (see http://blog.chromium.org/2011/06/new-chromium-security-features-june.html for more information). 

    - Firefox currently supports the use cases as described above.

    - Safari won't show the login dialog. You can get around that by inserting a hidden `<iframe>` element linking to 
    the protected url. This will trigger the authentication popup and once the user has authenticated, you can 
    execute `XMLHttpRequests` as usual.

    - Internet Explorer somewhat support CORS in IE8 and IE9 using the XDomainRequest object (but has limitations).

A custom implementation such as Keymaker can solve these kind of problems. The implementation is no longer provided 
by the browser but in our hands. Keymaker has to implemented on both the server and the client side. See the link below
for implementation details.

## Background Information
- [Advanced HTTP Management Use Cases](https://docs.google.com/document/d/1OmnnBpVOTooKaR-of8NgUeQvvahypFu9j-0OA-JadXs/edit?usp=sharing) 

## Issues & Branches
- Tracking issue: https://issues.jboss.org/browse/WFLY-763
    - Server side: https://issues.jboss.org/browse/WFLY-1480
    - Client side: https://issues.jboss.org/browse/WFLY-1481
- Branches: 
    - Server side: https://github.com/hpehl/wildfly/tree/keymaker
    - Client side: n/a
For the long term we'd like to make the console independent from the rest of the WildFly distribution. 
As the console is built with GWT and “merely” consists of static resources like HTML, JavaScript and CSS, the 
idea is to have a dedicated host which serves these resources. When loading the console the user can manage a 
list of server instances and chooses the one he likes to connect to. The server instances are stored in the 
browsers local storage, so they will be available the next time the console is launched. 

Using this kind of setup brings us several advantages:

- We can update the console independently from the rest of the WildFly code base
- We can deploy the console to various (web)app stores like Firefox Marketplace or Chrome Web Store
- We can have different console versions with different feature sets (nightly, beta, stable)
- Using one console you can connect to different server instances running different setups (development, staging, production)

In order to make this work, we need a way to solve restrictions that come with 
the [same origin policy](http://en.wikipedia.org/wiki/Same_origin_policy) (SOP). Such restrictions arise 
when the console is served from origin A, but talks to the management layer on origin B. There are 
several ways to address this:

- Server Side Proxies
- [JSON with padding](http://en.wikipedia.org/wiki/JSONP) (JSONP)
- [Cross-Origin Resource Sharing](http://www.w3.org/TR/cors/) (CORS)

CORS is the most appropriate way to deal with SOP restrictions. It is [supported](http://caniuse.com/#search=cors) by
most browsers and easy to implement on the server side. For further information about CORS 
see [this blog post](http://hpehl.info/independent-jboss-admin-console.html).

## Issues & Branches
- Tracking Issue: https://issues.jboss.org/browse/WFLY-1014
    - Server side: https://issues.jboss.org/browse/WFLY-1478
    - Client side: https://issues.jboss.org/browse/WFLY-1479
- Branches: 
    - Server side: https://github.com/hpehl/wildfly/tree/cors
    - Client side: https://github.com/hpehl/console/tree/cloud

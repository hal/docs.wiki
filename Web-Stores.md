A first preview of an independent management console is deployed at 
OpenShift: https://console-hpehl.rhcloud.com and available as an app 
in the Mozilla Marketplace: https://marketplace.firefox.com/app/kea/. 

Please note that you must have a CORS enabled server instance running in order to connect 
from the console. You can build one by yourself using the “cors” branch of the WildFly code 
base: https://github.com/hpehl/wildfly/tree/cors. Follow the steps in the README to build the 
server.

Due to the limitations regarding authentication and CORS, the solution described here will 
only work in Firefox and Safari. If you want to use Chrome make sure to use the 
`--allow-cross-origin-auth-prompt` command line option.

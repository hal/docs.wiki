A HAL release stream begins when the commitment for a particular WildFly / EAP baseline and corresponding core model and console version is being made. This typically happens at the time of an WildFly / EAP release or at least aligned with it's roadmap. From this point on, any extension is locked to a particular core model and console version that is compatible with the WildFly / EAP baseline.

## EAP 6.1.x Stream 

* Based on Core Console 1.5.x
* Branch: https://github.com/hal/release-stream/tree/EAP_6.1.x

### Extensions

Plugin | Version | Branch
--- | --- | ---
Teiid | 1.1.0.Final | https://github.com/teiid/teiid-web-console/tree/1.1.x (1.1.x)
Switchyard | 1.0.x | https://github.com/jboss-switchyard/console (master)
PicketLink | 1.0.x | https://github.com/picketlink2/picketlink-console (TBD)

### Core Components

Plugin | Version | Branch
--- | --- | ---
Teiid | 1.5.x | https://github.com/hal/core	
"datasources"| "2.0.0"| https://github.com/hal/core
"ee"| "2.0.0"| https://github.com/hal/core
"ejb3"| "2.0.0"| https://github.com/hal/core
"infinispan"| "2.0.0"| https://github.com/hal/core
"jacorb"| "1.2.0"| https://github.com/hal/core	
"jca"| "1.2.0"| https://github.com/hal/core	
"jgroups"| "2.0.0"| https://github.com/hal/core	
"jpa"| "1.2.0"| https://github.com/hal/core
"logging"| "1.2.0"| https://github.com/hal/core
"mail"| "1.2.0"| https://github.com/hal/core
"messaging"| "2.0.0"| https://github.com/hal/core
"modcluster"| "1.3.0"| https://github.com/hal/core
"naming"| "2.0.0"| https://github.com/hal/core	
"resource-adapters"| "1.2.0"| https://github.com/hal/core	
"security"| "1.2.1"| https://github.com/hal/core
"threads"| "1.1.0"| https://github.com/hal/core
"transactions"| "1.2.0"| https://github.com/hal/core	
"webservices"| "1.2.0"| https://github.com/hal/core

### Tracking Issue

* https://issues.jboss.org/browse/WFLY-1474

## Wildfly 8.0.x Stream 

Status: TBD

### Tracking Issue

* https://issues.jboss.org/browse/WFLY-1476
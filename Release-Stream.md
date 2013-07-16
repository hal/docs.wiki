The HAL release stream is the "master" console based on a core management console plus all available extensions for that version. The extensions are realized as compile time addons that are pulled in as maven dependencies at build time. The release stream does target three different platforms:

* EAP: [JBoss Enterprise Application Platform](http://www.redhat.com/products/jbossenterprisemiddleware/application-platform/)
* AS: [JBoss Application Server 7](http://www.jboss.org/jbossas)
* WF: [Wildfly Application Server](http://wildfly.org)  

## Versioning Scheme

The HAL release stream corresponds to a specific version of the core management console. Each minor version of the core management console maps to a major version of the HAL release stream. Since the extension mechanism was introduced in core management console 1.5.x, this version is the baseline for the HAL release stream:

Core Management Console | HAL Release Stream
--- | ---
1.5.x | 1.x
1.6.x | 2.x
1.7.x | 3.x
1.8.x | 4.x
... | ...

Micro updates to the core management console result in minor updates in the HAL release stream. Micro updates in the HAL release stream are used for new extensions or updates to existing extensions:

HAL Release Stream | Reason for new version
--- | ---
1.4.0.Final | Based on core management console 1.5.4.Final
1.4.1.Final | Bugfix in PicketLink extension
2.3.0.Final | Based on core management console 1.6.3.Final
2.4.0.Final | Update core management console to 1.6.4.Final
2.4.1.Final | New extension SwitchYard
2.4.2.Final | Bugfix in Teiid extension
3.0.0.Final | Based on core management console 1.7.0.Final

Not every version of the core management console results in a new version of the HAL release stream. The HAL release stream will be published at regular intervals and will be based on the latest core management console version.

## Streams

* [[1.x Stream|1.x-Stream]]
* [[2.x Stream|2.x-Stream]]
* [[3.x Stream|3.x-Stream]]

Prior to switch to the HAL release stream there were these core management console releases:

Core Console Version | Target | Tag
--- | --- | ---
1.4.1.Final | AS 7.1.x | https://github.com/jbossas/console/tree/1.4.1.Final
1.5.2.Final | EAP 6.1.0 | https://github.com/hal/core/tree/v.1.5.2.Final

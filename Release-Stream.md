The HAL release stream is the "master" console based on a core management console plus all available extensions for that version. The extensions are realized as compile time addons that are pulled in as maven dependencies at build time. The release stream does target three different platforms:

* EAP: [JBoss Enterprise Application Platform](http://www.redhat.com/products/jbossenterprisemiddleware/application-platform/)
* AS: [JBoss Application Server 7](http://www.jboss.org/jbossas)
* WF: [Wildfly Application Server](http://wildfly.org)  

## Versioning Scheme

The HAL release stream corresponds to a specific version of the core management console. Since the extension mechanism was introduced in core management console 1.5.x, this version is the baseline for the HAL release stream:

HAL Release Stream | Core Management Console
--- | ---
1.x | 1.5.x
2.x | 2.x

Not every version of the core management console results in a new version of the HAL release stream. The HAL release stream will be published at regular intervals.

## Streams / Targets

* [[1.x Stream|1.x-Stream]] / EAP 6.1
* [[2.x Stream|Releases]] / EAP 6.2, 6.3, 6.4 & Wildfly 8.x, 9.x

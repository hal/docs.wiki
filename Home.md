HAL is the codename for the release coordination of a management console that can be used across products. The core management console supports extensions for layered products. These extensions are realized as compile time addons that are pulled in as maven dependencies. The core management console provides an SPI for extensions to be declared and integrated at build time. To simplify the distribution of extensions across products, HAL provides a release stream, that contains all extensions that products might rely on. Extensions are only activated if their corresponding runtime services / subsystems are available. 

## Project
Project related information.

- [Roadmap](https://issues.jboss.org/browse/WFLY/component/12317452#selectedTab=com.atlassian.jira.plugin.system.project%3Acomponent-roadmap-panel)
- [Issue Tracking](https://issues.jboss.org/browse/WFLY/component/12317452#selectedTab=com.atlassian.jira.plugin.system.project%3Acomponent-issues-panel)
- [Source Code](https://github.com/hal/)
- [Releases](https://github.com/hal/docs/wiki/Releases)

## Core Components
The main building blocks.

- [Core UI](https://github.com/hal/core)
- [HAL Release Stream](wiki/Release-Stream)
- [Widget Library](https://github.com/hal/ballroom)
- [UX Elements](http://heiko-braun.github.com/pages/as7/docs/ux.html)
- [[Extensions]]

## What's cooking?
Current activities around future enhancements.
- [Wildfly 8 Updates](https://issues.jboss.org/browse/WFLY-1471)
- [[CORS]]
- [[Keymaker]]
- [[Web Stores]]
- [DMR.js](https://github.com/hal/dmr.js)
- [DMR.dart](https://github.com/hal/dmr.dart)
- [Useware Kernel](https://github.com/hal/docs/wiki/Useware)
- [Access Control](https://github.com/hal/docs/wiki/Access-Control)
- [NG-Plugins](https://github.com/hal/docs/wiki/NG-Plugins)

## Community
We are using the Wildlfy mailing lists and/or IRC for discussions of technical matters, improvements, proposed patches, etc:
 
- https://lists.jboss.org/mailman/listinfo/wildfly-dev
- irc.freenode.net#wildfly-dev

## Blogs
- [Heiko](http://hbraun.info/category/jboss-as7/)
- [Harald](http://hpehl.info)
 
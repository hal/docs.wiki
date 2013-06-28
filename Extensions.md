Extensions are compile time add-ons pulled in as maven dependencies during the build of the management console. They're available since version 1.5.0.Final. They allows you to implement and provide UI extensions which are assembled at compile time.

It’s a bare bone, lowest common denominator approach that provides the freedom to implement extension UI’s by arbitrary means. We ship a set of default components and building blocks, but the plumbing has to be done manually.

Extensions are currently used by the following projects to integrate with the management console:

- Switchyard: https://github.com/jboss-switchyard/console
- Teiid: https://github.com/teiid/teiid-web-console
- PicketLink: https://github.com/picketlink2/picketlink-console
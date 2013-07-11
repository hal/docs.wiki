A HAL release stream begins when the commitment for a particular WildFly / EAP baseline and corresponding core model and core console version is being made. This typically happens at the time of an WildFly / EAP release or at least aligned with it's roadmap. From this point on, any extension is locked to a particular core model and core console version that is compatible with the WildFly / EAP baseline. HAL reflects this version: 

- Core Console 1.5.4.Final &rarr; HAL Release Stream 1.5.4.Final (branch "1.5.x")
- Core Console 1.6.1.Final &rarr; HAL Release Stream 1.6.1.Final (branch "1.6.x")
- ...

As a rule of thumb there will be a branch in the release stream for every minor version number of the core console. The master branch of the release stream will refer to the most recent core console. The master branch is the only branch wehre snapshots are used. All other branches will use final versions whenever possible. 

Extensions build against a particular core console version will be released through the HAL release stream. HAL will be released on a 8 week cycle (time boxed). New core console release will be announced through the mailing list. Extension owners are encouraged to update their projects accordingly. If you  have any new extensions, or an updated version we expect you to send a pull request for the release-stream (hal/release-stream):

1. Pick the matching branch
2. Adjust the version number of your extension in `pom.xml`
3. Send a pull request

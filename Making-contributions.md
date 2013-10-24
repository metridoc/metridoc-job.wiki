### Versioning
--------------
If there are any changes to a metridoc component, best efforts should be made to release a new version on a
weekly basis (preferably on Friday).  This would be a 0.1 change in the version number.  If a serious bug is found, or a new feature needs to be added immediately to make a dependent project work in development, this should be a 0.0.1 version increment.  If a component has been in production for a long time(at least a few months), a component author can increment the version by 1.  

### Releasing a Grails Plugin
-------------------------

All MetriDoc plugins are stored in maven format at [bintray](https://bintray.com/) in the metridoc [repository](https://bintray.com/upennlib/metridoc).  For the most part, the publishing process is more or less automated based on versions that are set in the grails project.  Upenn's internal Jenkins server will automatically build and publish the plugin provided it is setup properly.  During the build, the project's current version will be compared to available versions published in bintray, if the version is not a `SNAPSHOT` and has not already been released, the build will publish the artifact to bintray.  Since jenkins typically builds all branches, a version increment should be directly added to the master so jenkins does not release an artifact based on a branch.  

Although not required, it is a good idea to tag the source code after a release has occurred (ie wait until jenkins successfully builds it and publishes to bintray).  You can issue the following commands after substituting appropriate versions

```
git tag -a v<version> -m "releasing <version>"
git push origin v<version>
```

When tagging versions, we use the convention of prepending the version number with `v`.  More info on git tagging is [here](http://git-scm.com/book/en/Git-Basics-Tagging).  
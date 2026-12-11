# Temporary Maven repository: asset-pipeline Grails 10 preview

This branch holds `cloud.wondrify:*:5.3.0-grails10-preview.1` (and earlier Grails 9 previews), built from
[`feat/grails-9-plugin-descriptor`](https://github.com/codeconsole/asset-pipeline/tree/feat/grails-9-plugin-descriptor)
(wondrify/asset-pipeline#503) against apache/grails-core#17162.

It exists only so the CI of apache/grails-core#17162 can run with an asset-pipeline that has the Grails 10 `plugin.json`
descriptor, before either project is published. It is not a release, the artifacts are unsigned, and the branch
is deleted once asset-pipeline publishes its Grails 10 line.

Repository URL: `https://raw.githubusercontent.com/codeconsole/asset-pipeline/maven-repo`

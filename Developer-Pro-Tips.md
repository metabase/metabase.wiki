### Trying out branches using Docker

All branches are automatically built on Docker Hub under the [`metabase/metabase-head`](https://hub.docker.com/r/metabase/metabase-head/tags) repository. You can try out any branch by running something like `docker run --rm -it -p 3000:3000 metabase/metabase-head:BRANCH_NAME`  (`master` is mapped to the `latest` tag). You should verify the image has been built recently, as it can take several hours if there's a backlog of builds.

### Closing issues using keywords

You can automatically close an issue when a PR is merged by including a comment like `Resolves #1234` in the PR comments: https://help.github.com/en/articles/closing-issues-using-keywords

### Suggested Reading

#### General

* [Glossary](https://github.com/metabase/metabase/wiki/Metabase-Glossary)
* [MBQL Reference](https://github.com/metabase/metabase/wiki/(Incomplete)-MBQL-Reference)

#### Frontend

* [JavaScript Style Guide](https://github.com/metabase/metabase/wiki/Frontend:-Style-Guide)
* [Entity Loaders](https://github.com/metabase/metabase/wiki/Frontend:-Entity-Loaders)
* [Translation Guide](https://github.com/metabase/metabase/wiki/Frontend:-Translation-Guide)
* [Metabase Components + Internal Tools](https://stats.metabase.com/_internal)

#### Backend

* [Clojure Style Guide](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide)
* [Dev Secrets](https://github.com/metabase/metabase/wiki/Metabase-Backend-Dev-Secrets)
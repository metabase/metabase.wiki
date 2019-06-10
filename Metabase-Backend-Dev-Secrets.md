## Starting a server from the REPL

```clj
(require 'metabase.core 'metabase.server 'metabase.db 'metabase.handler)
(metabase.server/start-web-server! #'metabase.handler/app)
(metabase.db/setup-db!)
(metabase.core.initialization-status/set-complete!)
```
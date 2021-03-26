Include the schema cartographer library as a dependency in your project. Then connect to a [peer server](https://docs.datomic.com/on-prem/peer/peer-server.html#running) repl.

[![Clojars Project](https://img.shields.io/clojars/v/schema-cartographer.svg)](https://clojars.org/schema-cartographer)

Then from a repl:

``` clojure
(ns your-namespace
  (:require
    [datomic.client.api :as d]
    [schema-cartographer.core :as cartographer]))

(def client (d/client {:server-type :peer-server
                       :secret "mysecret"
                       :access-key "myaccesskey"
                       :endpoint "localhost:8998"
                       :validate-hostnames false}))

(def conn (d/connect client {:db-name "your-db-name"}))
(def db (d/db conn)))

;; Arguments to the save-explore-schema-edn
;; 1) `db` 
;; 2) `path` to save the resulting schema file to
(cartographer/save-schema-edn db "resources/db-schema.edn")
```

Progress will be logged to the repl while the utility is running.

Load the resulting output file in the UI that resides at https://schema-cartographer.com
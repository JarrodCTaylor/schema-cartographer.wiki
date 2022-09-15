Include the schema cartographer library and the [client api](https://docs.datomic.com/cloud/client/client-api.html#installing) as a dependencies in your project.

[![Clojars Project](https://img.shields.io/clojars/v/schema-cartographer.svg)](https://clojars.org/schema-cartographer)

Then from a repl:

``` clojure
(ns your-namespace
  (:require
    [datomic.client.api :as d]
    [schema-cartographer.core :as cartographer]))

(def region "us-east-1")
(def system "your-system")

(def cfg-map {:server-type :ion
              :region region
              :system system ; <stack-name> also called <system-name>
              :endpoint (str "http://entry." system "." region ".datomic.net:8182/")
              :proxy-port 8182})

(def client (d/client cfg-map))
(def conn (d/connect client {:db-name "your-database"})))


;; Arguments to the save-explore-schema-edn
;; 1) `db` 
;; 2) `path` to save the resulting schema file to
;; 3) `ref-search-limit` This is the number of referenced entities to inspect when creating relationships maps can be `nil` for no limit. If `nil` this could take a LONG time for large databases
;; 4) `db-type` this should be :cloud
(cartographer/save-explore-schema-edn db "resources/db-schema.edn" 2000000 :cloud)
```

Progress will be logged to the repl while the utility is running.

Load the resulting output file in the UI that resides at https://schema-cartographer.com
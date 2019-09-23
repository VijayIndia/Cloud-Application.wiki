**Step 1:** Install Couchbase 6.0 which is compatible with ElasticSearch.

**Step 2:** Install [ElasticSearch 5.6.8](https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.8.msi). Reason is ElasticSearch Transport Couchbase plugin is supported only till 5.X.After 5.X standalone server is used,there is not much documentation on it.

**Step 3:** Install plugin ElasticSearch-transport-couchbase


**Installig ElasticSearch 5.6.8:**

	->Download and Install .msi version so that it will install as a windows service

**Install Plugin ElasticSearch-transport-couchbase:**

	    ->In command prompt ,Go to ElasticSearch bin folder (Ex: cmd:- cd H:\ElasticSearch\elasicsearch-5.6.8.1\bin)

        ->Install elasticsearch-transport-couchbase-plugin using the following command cmd:- elasticsearch-plugin.bat https://github.com/couchbase/couchbase-elasticsearch-connector/releases/download/3.0.2-cypress/elasticsearch-transport-couchbase-3.0.2-cypress-es5.6.8.zip

        ->Will receive some warnings regarding Permissions ,but after that will receive the success message as 'DONE Installed transport-couchbase'

        ->In C:\ProgramData\Elastic\Elasticsearch\config\elasticsearch.yml configure the couchbase Credentials as 
          
          couchbase.username: Administrator
          couchbase.password: *******
          couchbase.maxConcurrentRequests: 1024

        ->

	
	

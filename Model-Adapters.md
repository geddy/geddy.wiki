We currently support mongo, riak, postgres and a memory model adapter which is useful for testing purposes. 

## Setting a Default Model Adapter
In your config/development.js (or production.js) you can specify a modelAdapter

    var config = {
      model: {
        defaultAdapter: 'memory'
      }
    };

## Model adapter configuration 
The adapter's configuration is also set in config/development.js (or production.js) you have to specify your model adapter settings. Each modelAdapter has specific configuration so we will cover them individually. 

### Mongo
    var config = {
      // Other settings
    , model: {
        defaultAdapter: 'mongo'
      }
    , db: {
      mongo: {
        dbname: 'model_test'
      }
    };

If you are deploying on a multi-user server, it is probably best to use mongodb in secure mode, ie. with authentication. See [mongodb authentication](http://www.mongodb.org/display/DOCS/Security+and+Authentication). In this case, you'll need more settings in config. For example:

### Mongo
    var config = {
      // Other settings
    , model: {
        defaultAdapter: 'mongo'
      }
    , db: {
      mongo: {
        dbname: 'model_test'
      , port: '27017'
      , host: 'localhost'
      , prefix: 'big_proj_'
      , username: 'adminguy'
      , password: 'adminpass'
      }
    };

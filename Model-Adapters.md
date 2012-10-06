We currently support mongo, riak, postgres and a memory model adapter which is useful for testing purposes. 

## Setting a Default Model Adapter
In your config/development.js (or production.js) you can specify a modelAdapter

    var config = {
      model: {
        defaultAdapter: 'memory'
      }
    };

## Model adapter configuraiton 
The adapter's configuration is also set in config/development.js (or production.js) you have to specify your model adapter settings. Each modelAdapter has specific configuraiton so we will cover them individually. 

### Mongo
    var config = {
      // Other settings
    , db: {
      mongo: {
        dbname: 'model_test'
      }
    };


A Geddy app can be created without using the CLI startup-script. The following is an example:

    var geddy = require('../geddy');
    
    if (geddy.isMaster) {
      geddy.config({
        environment: 'production'
      , workers: 4
      }); 
    }   
    
    geddy.start();

Geddy apps use the "cluster" module, which re-runs the same script as a worker. Any code you only want to run only in the master process should be blocked off with a test for `geddy.isMaster`. This would be where you pass any configuration-options to your Geddy app.







    var geddy = require('../geddy');
    
    if (geddy.isMaster) {
      geddy.config({
        environment: 'production'
      , workers: 4
      }); 
    }   
    
    geddy.start();
A Geddy app can be created without using the CLI startup-script.

Geddy needs to be installed localy in your apps node_modules directory for this to work.

If you want to run Geddy with its built-in clustering (which uses Node's built-in "cluster" module), start your application up like this:

    var geddy = require('geddy');
    
    geddy.config({
      environment: 'production'
    , workers: 4
    }); 

    geddy.start();      


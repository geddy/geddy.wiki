A Geddy app can be created without using the CLI startup-script.

If you want to run Geddy with its built-in clustering (which uses Node's built-in "cluster" module), start your application up like this:

    var geddy = require('geddy');
    
    geddy.startCluster({
      environment: 'production'
    , workers: 4
    }); 

If you're operating in an environment that disables Node's native clustering (e.g., NodeJitsu), you can start and run your application in a single Node process, like so:

    var geddy = require('geddy');
    
    geddy.start({
      environment: 'production'
    }); 

(Note that currently, in single-process mode, all logging is simple dumped to the console. This will be fixed in a later release.)


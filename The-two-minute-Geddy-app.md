h3. Requirements

Things you'll need (no, these are not included in the two minutes):

* Geddy (See "http://geddyjs.org/":http://geddyjs.org/ for current version)
* Node.js (See "http://geddyjs.org/":http://geddyjs.org/ for current required version)
* SQLite, PostgreSQL, CouchDB
* Database bindings for Node (see docs for setting up "SQLite":http://wiki.github.com/mde/geddy/install-sqlite-and-node-sqlite or "Postgres":http://wiki.github.com/mde/geddy/install-postgresql-and-node_postgres) CouchDB does not require database bindings.

NOTE: For Postgres, your database user *must* have the ability to create databases and tables.

h3. Create the app

Create your Geddy app:

<pre>
<code>mde@localhost:~/work$ geddy app bytor
Created app bytor.</code>
</pre>

Check your app is running:

<pre>
<code>mde@localhost:~/work/bytor$ geddy
Geddy running at port 4000 (development mode)</code>
</pre>

Go to http://localhost:4000/ -- you should see the following:

"Attention all planets of the Solar Federation"

h3. DB config

Turn on database support. Edit your development config file:

<pre>
<code>mde@localhost:~/work/bytor$ vi config/environments/development.js</code>
</pre>

Set the appropriate values in config.database. See "Sample DB configs.":http://wiki.github.com/mde/geddy/sample-db-configs

module.exports = config;</code>
</pre>

Create the database.

(Remember, with Postgres, your database user has to have enough privileges to create a database.)

<pre>
<code>mde@localhost:~/work/bytor$ geddy-gen db:create
Creating DB for development.js...</code>
</pre>

h3. Model stub

Create your model stub:

<pre>
<code>mde@localhost:~/work/bytor$ geddy-gen resource snow_dog
[ADDED] ./app/models/snow_dog.js
[ADDED] ./app/controllers/snow_dogs.js
resources snow_dogs route added to ./config/router.js
Updated inflections map.
Created view templates.</code>
</pre>

Test your model stub:

<pre>
<code>mde@localhost:~/work/bytor$ geddy
Geddy running at port 4000 (development mode)</code>
</pre>

Go to http://localhost:4000/snow_dogs.html. You should see the following:

    Params

        * extension: html
        * controller: SnowDogs
        * action: index
        * method: GET

h3. Model properties, etc.

Kill the server (Ctrl+c), and change your model as desired.

<pre>
<code>mde@localhost:~/work/bytor$ vi app/models/snow_dog.js</code>
</pre>

Add some properties, validations, methods:

<pre>
<code>var SnowDog = function () {

  this.property('login', 'string', {required: true});
  this.property('password', 'string', {required: true});
  this.property('lastName', 'string');
  this.property('firstName', 'string');

  this.validatesPresent('login');
  this.validatesFormat('login', /[a-z]+/, {message: 'Subdivisions!'});
  this.validatesLength('login', {min: 3});

  // Uncomment the below to validate password confirmation 
  // Use with the name of the other field to compare with
  // this.validatesConfirmed('password', 'confirmPassword');

  // Use with any function that returns a Boolean
  this.validatesWithFunction('password', function (s) { 
      return s.length > 0;
  });

  // Can define methods for instances like this
  this.someMethod = function () {
    // Do some stuff
  };

};

exports.SnowDog = SnowDog;</code>
</pre>

h3. Scaffold

Generate your scaffold from the model file you just edited:

<pre>
<code>mde@localhost:~/work/bytor$ geddy-gen scaffold snow_dog
Created client-side model JavaScript files.
Created controller and views for snow_dog.</code>
</pre>

Fire up the server again:

<pre>
<code>mde@localhost:~/work/bytor$ geddy
Geddy running at port 4000 (development mode)</code>
</pre>

Go to http://localhost:4000/snow_dogs.html, and start creating, editing, removing items.

That's it.
Use a before-filter to require authentication for all controller actions in your app.

    /**
      @description Asynchronous before-filter that ensures a user
      has OAuth2-authorized the app, and has a valid access-token.
    */
    var requireAuthorization = function (complete) {
      var self = this
        , opts
        , config = geddy.config
        , app = config.clientApp
        , code
        , req
        , url;

      // If there's no session with an access-token
      if (!this.session.get('accessToken')) {
        code = this.params.code;
        // Have code, get access_token
        if (code) {
          url = config.oauthProvider +
              '/oauth2/access_token.json?client_id=' + app.id +
              '&client_secret=' + app.secret + '&code=' + code;
          // Grab the OAuth2 access-token
          geddy.request({url: url}, function (err, data) {
            var token = data.access_token.token;

            // Prevent session-fixation
            self.session.reset();

            // Save the access-token for all API-requests
            self.session.set('accessToken', token);

            self.redirect('/');
            complete();
          });
        }
        // No code, do OAuth2 hokey-pokey
        else {
          this.redirect('/authorize');
          complete();
        }
      }
      // We have a session with an access-token
      else {
        // Do any other stuff you might need to do before
        // running the action (e.g., do API calls to set up
        // user-data)
        complete();
      }
    };

    var Application = function () {
      this.protectFromForgery();
      this.before(requireAuthorization, {
        except: ['authorize', 'healthcheck']
      , async: true
      });

    };

    exports.Application = Application;




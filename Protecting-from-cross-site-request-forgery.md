Geddy provides basic, built-in protection from cross-site request forgery. This ensures that requests with destructive methods (e.g., PUT, POST, DELETE) are only made from pages served from your server. To enable this protection, simply call the `protectFromForgery` method on the desired controllers. (To add this protection for all controllers, call it in the Application controller.)

For example:

    var Application = function () {
      this.protectFromForgery();
    };
    
    exports.Application = Application;
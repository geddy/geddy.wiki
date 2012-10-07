Geddy provides internationalization support out of the box, with localized error messages in the following languages:

* Chinese (Simplified)
* English (US)
* German (Germany)
* Japanese (Japan)
* Portuguese (Brazil)
* Spanish (Spain)

You can set a specific locale at the request level, or a default one for your entire app. The default locale if you don't set one is American English ('en-us').

### Setting a locale for your app

Set a locale in your environment.js using the 'i18n' property:

    ...
    , i18n: {
        defaultLocale: 'ja-jp'
      }
    ...


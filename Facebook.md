### Common (both explicit and implicit)

* Create your Facebook application - https://developers.facebook.com/apps

### Explicit

* Provide some data to FacebookLoginActionImpl from facebook-explicit:
    * Facebook application Id (clientId)
    * Valid redirect URL (you need to configure it in your Facebook application settings)
    * _Optional:_ list of [Facebook permissions](https://developers.facebook.com/docs/facebook-login/permissions/)

### Implicit

* Call FacebookInitializer.init() in your Application's onCreate()

* Create resources file inside res/values and add your Facebook application ID like is shown below:

```android
  <string name="facebook_app_id">{your-application-ID}</string>
  <string name="fb_login_protocol_scheme">fb{your-application-ID}</string>
```

* Don't forget to add hash-key to your Facebook application

    _[How to create Android Facebook Key Hash?](https://stackoverflow.com/questions/7506392/how-to-create-android-facebook-key-hash)_

* _Optional:_ Provide list of Facebook read [permissions](https://developers.facebook.com/docs/facebook-login/permissions/) to FacebookLoginActionImpl from facebook-implicit
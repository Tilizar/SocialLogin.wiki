### Common (both explicit and implicit)

* Create VK application - https://vk.com/apps?act=manage

### Explicit

* Provide some data to VkontakteLoginActionImpl from vkontakte-explicit:
    * VK app Id (clientId)
    * Valid redirect URL
    * _Optional:_ list of [VK permissions](https://vk.com/dev.php?method=permissions)

### Implicit

* Call VkontakteInitializer.init() in your Application's onCreate()

* Create resources file inside res/values and add your VK app ID like is shown below:

```android
  <integer name="com_vk_sdk_AppId">{your-app-ID}</string>
```

* Don't forget to add fingerprint to your VK application

    _[How to do it?](https://github.com/VKCOM/vk-android-sdk#certificate-fingerprint-receiving)_

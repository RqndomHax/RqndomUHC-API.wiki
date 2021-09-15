To start using the API you will have to add in your `plugin.yml` the following line:

```yml
depend: [RqndomUHC]
```

You also have to put the `RqndomUHC.jar` in your `plugins` folder

Now you will need to get the API in your plugin.

Here is an example on how to do this:

```java
public class Main extends JavaPlugin {

    UHCAPI api;

    ```java
    @Override
    public void onEnable() {
        GetUHCAPI uhcapi = (GetUHCAPI) Bukkit.getServicesManager().load(GetUHCAPI.class); // We're getting the API

        if (uhcapi == null) {    // If the API couldn't be found we'll stop the plugin
            onDisable();
            return;
        }
        api = uhcapi.getUHCAPI();    // We're saving the api for later use
        super.onEnable();
    }

}
```

Now everything is set up, you can interact with the api using the "api" variable.

Good luck !
To create a scenario you have to create a Class implementing from `RScenario`

```java
public class SCatEyes implements RScenario {

    @Override
    public void init() {
    }

    @Override
    public void destroy() {
    }

    @Override
    public void init(RGamePlayer gamePlayer) {
    }

    @Override
    public RValue getScenarioInfos() {
        return this;
    }

}
```

Then you will have to make it extends from `RValue` to set an author, item and a name.

```java
public class SCatEyes extends RValue implements RScenario {

    public SCatEyes() {
        addObject("item", Material.GOLDEN_CARROT);
        addObject("author", "RqndomHax"); // It's better to set the author to the original scenario's author
        addObject("name", "Cat eyes");
    }


    @Override
    public void init() {
    }

    @Override
    public void destroy() {
    }

    @Override
    public void init(RGamePlayer gamePlayer) {
    }

}
```

Then you can make your scenario, here is an example

```java
public class SCatEyes extends RValue implements Listener, RScenario {

    final UHCAPI api;

    public SCatEyes(UHCAPI api) {
        this.api = api;
        addObject("item", Material.GOLDEN_CARROT);
        addObject("author", "unknown");
        addObject("name", "Cat eyes");
    }

    @Override
    public void init() {
        for (RGamePlayer gamePlayer : api.getGamePlayers())
            init(gamePlayer);
    }

    @Override
    public void destroy() {
            for (Player player : Bukkit.getOnlinePlayers().stream().filter(player -> api.getGamePlayer(player) != null).collect(Collectors.toSet()))
            player.removePotionEffect(PotionEffectType.NIGHT_VISION);
    }

    @Override
    public void init(RGamePlayer gamePlayer) {
        if (gamePlayer == null)
            return;
        Player player = gamePlayer.getPlayer();
        if (player == null || !player.isOnline())
            return;
        player.addPotionEffect(new PotionEffect(PotionEffectType.NIGHT_VISION, 9999999, 0, true));
    }

    @Override
    public RValue getScenarioInfos() {
        return this;
    }

    @EventHandler
    public void onPlayerJoin(PlayerJoinEvent event) {
        init(api.getGamePlayer(event.getPlayer()));
    }
}
```

Your scenario is now completed, you will have to register it.

```java
    @Override
    public void onEnable() {
        GetUHCAPI uhcapi = (GetUHCAPI) Bukkit.getServicesManager().load(GetUHCAPI.class);
        uhcapi.getUHCAPI().getRules().getScenariosManager().registerScenario("cateyes", new SCatEyes(uhcapi.getUHCAPI()));
    }
```
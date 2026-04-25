dTournaments exposes a public API for other plugins to query tournament data and register custom objectives.

---

## Accessing the API

The API is available after dTournaments has enabled. Access it via:

```java
DTournamentsAPI api = DTournamentsAPI.get();
```

This throws `IllegalStateException` if dTournaments is not enabled. It's safe to call from `onEnable()` if you depend on dTournaments, or guard it with a null check if it's a soft dependency.

---

## Querying Active Tournaments

```java
Collection<Tournament> active = api.getActiveTournaments();

for (Tournament t : active) {
    String name = t.getConfig().getDisplayName();
    long endsAt = t.getEndsAt(); // Unix timestamp in ms
    Set<UUID> participants = t.getParticipants();
    long myScore = t.getScore(playerUuid);
}
```

---

## Registering a Custom Objective

Create a class that extends `AbstractInternalObjective` and implement the Bukkit event listener for your objective. Register it in your plugin's `onEnable`:

```java
public class MyCustomObjective extends AbstractInternalObjective {

    public MyCustomObjective(Plugin plugin) {
        super(plugin);
    }

    @Override
    public String getId() {
        return "my_custom_objective";  // Used in tournament configs as: objective: my_custom_objective
    }

    @Override
    public String getDisplayName() {
        return "My Custom Objective";
    }

    @Override
    public boolean isAvailable() {
        return true; // Return false to skip registration (e.g. if a required plugin is absent)
    }

    @EventHandler
    public void onSomethingHappen(SomeEvent event) {
        if (getActiveTournaments().isEmpty()) return;

        DTournaments.getInstance().getTournamentManager()
            .incrementScore(event.getPlayer().getUniqueId(), getId(), 1);
    }
}
```

Then register it:

```java
// In your plugin's onEnable, after dTournaments has enabled
DTournamentsAPI api = DTournamentsAPI.get();
api.registerObjective(new MyCustomObjective(this));
```

`AbstractInternalObjective` handles event registration and provides `getActiveTournaments()` as a convenience method that returns only tournaments currently using your objective's ID.

---

## Maven / Gradle Dependency

> **Note:** dTournaments is not yet published to a central Maven repository. Until it is, install the JAR locally or use a local file system dependency.

**Maven (local JAR):**
```xml
<dependency>
    <groupId>com.dogetennant</groupId>
    <artifactId>dtournaments</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
    <systemPath>${project.basedir}/libs/dTournaments.jar</systemPath>
</dependency>
```

**Gradle:**
```groovy
compileOnly files('libs/dTournaments.jar')
```

---

## `plugin.yml` Dependency

```yaml
# plugin.yml of your plugin
softdepend:
  - dTournaments
# or if it's required:
depend:
  - dTournaments
```

Using `softdepend` means your plugin loads after dTournaments if present, but still loads if it isn't. Guard your API calls accordingly.
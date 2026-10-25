DevWorld 3 is meant for your dev environment, not for modpacks. Add it to the run of the mod you are developing so you can test it in a flat world with one click.

## Versions

There is one jar per loader and Minecraft version:

| Minecraft | Fabric | Forge | NeoForge |
|-----------|--------|-------|----------|
| 1.19.2    | yes    | yes   |          |
| 1.20.1    | yes    | yes   |          |
| 1.21.1    | yes    |       | yes      |
| 26.1      | yes    |       | yes      |
| 26.2      | yes    |       | yes      |
| 26.3      | yes    |       | yes      |

Fabric needs Fabric API. The jars are also on [Modrinth](https://modrinth.com/mod/fgQpIsgp) and [CurseForge](https://www.curseforge.com/minecraft/mc-mods/243748), and every release is on the [releases page](https://github.com/FireBall1725/DevWorld3/releases).

## Adding it to your Gradle project

Add the Maven repository in the `repositories { }` section:

```groovy
repositories {
    maven {
        name = "Blame Jared"
        url = "https://maven.blamejared.com"
    }
}
```

Then depend on the jar for your loader and version in `dependencies { }`. The artifact is `DevWorld3-{loader}-{minecraft version}` and the version is the release, for example `26.10.0`:

```groovy
dependencies {
    // Fabric (Loom)
    modLocalRuntime "ca.fireball1725.devworld:DevWorld3-fabric-1.21.1:26.10.0"
    // NeoForge (ModDevGradle)
    runtimeOnly "ca.fireball1725.devworld:DevWorld3-neoforge-1.21.1:26.10.0"
    // Forge (ForgeGradle)
    runtimeOnly fg.deobf("ca.fireball1725.devworld:DevWorld3-forge-1.20.1:26.10.0")
}
```

Pick the loader and version that match your run. Versions are written `year.month.revision`, so `26.10.0` is the first release of October 2026.

# 🧰 MinecraftDevelopmentKit

[![CurseForge Downloads](https://img.shields.io/curseforge/dt/869524?style=for-the-badge&logo=curseforge&color=F16436)](https://www.curseforge.com/projects/869524)
[![CurseForge Version](https://img.shields.io/curseforge/v/869524?style=for-the-badge&logo=curseforge&color=F16436)](https://www.curseforge.com/projects/869524)
[![CurseForge Game Versions](https://img.shields.io/curseforge/game-versions/580555?style=for-the-badge&logo=curseforge&color=F16436)](https://www.curseforge.com/projects/869524)
[![Discord](https://img.shields.io/badge/Discord-MDM-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/Unpet4xkKN)

🌎 **English** | [Español (MX)](README-ES_MX.md)

This MDK is only for **MinecraftForge**.<br>
Better documented MDK with more useful information than the official MinecraftForge MDK.

## 📦 Includes
- ⚙️ ForgeGradle 7 (mavenizer + renamer) running on Gradle 9
- 🧬 Mixin examples (refmaps wired without MixinGradle)
- 📖 Parchment mappings
- ☕ Simple Java introduction
- 🫙 Jar-in-Jar dependencies (official `net.minecraftforge.jarjar` plugin), working on dev runs (classpath) and production (nested jar + metadata)
- 🚀 Publishing to CurseForge and Modrinth (mod-publish-plugin)
- 🎛️ All tunable properties centralized in `gradle.properties`

## 🔗 Using other mods as dependencies
The buildscript already ships the repositories you need: [CurseMaven](https://www.cursemaven.com) (any CurseForge file as a maven artifact), [JitPack](https://jitpack.io) and Maven Central.

Mods are published **reobfuscated** (SRG names), but your dev environment runs on readable mappings. On ForgeGradle 7 the old `fg.deobf(...)` is replaced by `renamer.dependency(...)`, which deobfuscates the jar to your mappings:

```groovy
dependencies {
    // HARD DEPENDENCY: COMPILES AGAINST IT AND RUNS WITH IT IN DEV
    implementation renamer.dependency("curse.maven:jei-238222:5101366")

    // SOFT/OPTIONAL DEPENDENCY: COMPILE-TIME ONLY, GAME RUNS FINE WITHOUT IT
    compileOnly renamer.dependency("curse.maven:othermod-123456:1234567")
}
```

- 🧩 CurseMaven coordinates are `curse.maven:<slug>-<projectId>:<fileId>`; grab both IDs from the file page on CurseForge.
- 📄 Gradle only covers the *build*; the *loader* must also know about the dependency. Declare it in `mods.toml`:

```toml
[[dependencies.example_mod]]
    modId="jei"
    mandatory=true
    versionRange="[15.0.0,)"
    ordering="AFTER"
    side="BOTH"
```

- 🔒 `mandatory=true` makes Forge refuse to launch without the mod (use `false` for optional integrations).
- 🖥️ `side` restricts where the dependency is required: `CLIENT`, `SERVER` or `BOTH`.

### 🧭 What is `ordering` in mods.toml?
`ordering` tells Forge **when your mod loads relative to that dependency** during mod construction and lifecycle events:

- ⏭️ `AFTER` — your mod loads *after* the dependency. Use it for hard dependencies, so their registries and APIs already exist when your code touches them.
- ⏮️ `BEFORE` — your mod loads *before* the dependency. Useful when the other mod must react to things you register.
- 🎲 `NONE` — you don't care; Forge picks any order.

If you get `NullPointerException`s or missing registry entries only when another mod is installed, a wrong `ordering` is the usual suspect.

## 🫙 Jar-in-Jar: nesting libraries in your mod
Jar-in-Jar ("jarJar") ships third-party libraries **inside** your mod jar so users don't have to download them separately. This MDK uses the official `net.minecraftforge.jarjar` plugin, already wired:

```groovy
// CREATES THE jarJar CONFIGURATION AND THE jarJar TASK
jarJar.register()

dependencies {
    implementation(jarJar("io.github.llamalad7:mixinextras-forge:$mixinextra_version")) {
        transitive = false
        jarJar.configure(it) {
            range = mixinextra_version_range
        }
    }
}
```

- 🧪 `implementation(...)` puts the library on the **dev classpath**, so it works when you hit `runClient`.
- 📦 `jarJar(...)` nests the jar under `META-INF/jarjar/` with a `metadata.json` for **production**.
- 🎯 `range` is mandatory metadata: if two mods nest the same library, Forge picks the newest version that satisfies every declared range, and loads it **once**.
- 🔁 For it to survive reobfuscation, the final artifact must be built from the `jarJar` task output — that's why `reobfJar` here renames `tasks.named('jarJar')` instead of the plain `jar`. If you reobfuscate the base jar, the nested jars silently disappear.

MixinExtras is nested this way in this MDK, so you have a working end-to-end example.

## 🧬 What are mixins and how do I create them?
[Mixin](https://github.com/SpongePowered/Mixin) is a bytecode framework that injects your code **inside Minecraft's (or other mods') classes at class-load time**. When Forge has no event or hook for what you need, mixins are the standard tool.

Creating one takes three steps:

1. ✍️ Write the mixin class inside the mixin package (here `me.authorname.examplemod.mixins.impl`), annotated with the target class:

   ```java
   @Mixin(Minecraft.class)
   public class MinecraftMixin {
       @Inject(method = "openChatScreen", at = @At("HEAD"))
       private void inject$openChatScreen(String pDefaultText, CallbackInfo ci) {
           LOGGER.info("Chat is opened and you handle it with mixins");
       }
   }
   ```

2. 🗂️ Register the class name in the mixin config ([`example_mod.mixin.json`](src/main/resources/example_mod.mixin.json)) under `mixins` (common), `client` or `server`.
3. 🏷️ Ship the config: the `MixinConfigs` manifest attribute and the refmap are **already wired** by this MDK (`jar` manifest + `renamer.enableMixinRefmaps`), so steps 1 and 2 are all you do.

- 💉 Main annotations: `@Inject` (add code at a point), `@Redirect` (replace a call), `@Shadow` (reference a target member), `@Unique` (add your own member).
- 🧾 The *refmap* is a JSON generated at compile time that translates your readable names to SRG so the mixin applies in production; without MixinGradle, this MDK generates and remaps it through the renamer plugin — nothing to configure.
- ⚠️ Prefix `@Unique` members and injector methods with your modid (`example$field`, `inject$method`) to avoid clashing with other mods targeting the same class.

### ➕ What is MixinExtras and what does it add?
[MixinExtras](https://github.com/LlamaLad7/MixinExtras) is a library **on top of Mixin** focused on expressiveness and inter-mod compatibility. Vanilla `@Redirect`/`@ModifyConstant` are *exclusive*: two mods redirecting the same call crash. MixinExtras injectors **chain** instead:

- 🪢 `@WrapOperation` — wraps a call/field access and gives you an `Operation<T>` to invoke the original; multiple mods can wrap the same target.
- 🔀 `@ModifyExpressionValue` / `@ModifyReturnValue` — tweak a single expression or return value without replacing the whole instruction.
- 🚦 `@WrapWithCondition` — skip a call conditionally, still chainable.
- 📌 `@Local` / `@Share` — capture locals by type/name and share values between injectors without fragile LVT ordinals.

This MDK already puts it on the annotation processor + classpath and nests `mixinextras-forge` via jarJar, so you can use it out of the box.

## 📝 How to write changelogs
Semantically, [`CHANGELOG.md`](CHANGELOG.md) in this MDK is demonstrative and follows this format:

- 🏷️ Version title: `# 📦 UPDATE x.y.z.w [alpha|beta]`, newest version always on top.
- ⚙️ First the per-API changes (additions, removals, breaking changes), detailed for modders.
- ✨ Then new features, 🛠️ general changes and 🐛 bug fixes, in that order.
- 🪜 Sub-entries are allowed to justify or detail a change — explain the *why*, not just the *what*.

Technically, publishing consumes the file automatically:

```groovy
// CHANGELOG = EVERY LINE OF CHANGELOG.md UP TO THE FIRST EMPTY ONE
def getChangelogText() {
    return file('CHANGELOG.md').readLines('UTF-8').takeWhile { !it.isEmpty() }.join('\n')
}
```

- ✂️ The text is cut at the **first blank line**, and that block is what mod-publish-plugin uploads to CurseForge/Modrinth.
- 🚫 Therefore: no blank lines *inside* a version block; blank lines only *between* versions. Break that rule and you publish half a changelog.

## 🐘 Why install Gradle locally?
The wrapper (`gradlew`) downloads a full Gradle distribution **per version, per machine** — with several mod projects you end up with gigabytes of duplicated distributions and cold daemons everywhere.

- ⚡ A local install (Gradle 9+) shares one distribution and one warm daemon across all your projects: faster startups, fewer downloads, less disk.
- 🧰 You just type `gradle build` anywhere, even on a fresh clone with no network.
- 🤝 Both coexist: keep the wrapper for CI and reproducibility, use `gradle` for daily work. This MDK keeps the wrapper and the local install on the same major (Gradle 9) so behavior is identical.

## 🤖 AI as a copilot
Few modders have used AI for Minecraft modding so far, and its real effectiveness is unknown when working against **obfuscated code on versions below 26.1** — down here the game ships obfuscated and development relies on mappings, so an AI can hallucinate names or mix mapping sets.

Even so, this MDK ships twin `CLAUDE.md` and `AGENTS.md` files so AI tools can act as a **copilot** (not MS Copilot — just a plain copilot) while you program: they give the AI context about the toolchain, the conventions and the gotchas of this template so it assists instead of guessing. Both hold the same rules — `CLAUDE.md` for Claude Code, `AGENTS.md` for Codex — and include a cross-agent protocol so the two can split tasks and debate an implementation between them.

## ❓ FAQ
- 🎮 *Does this work for `X` mod version?*
  - This branch targets 1.20.1; check the other branches for older versions.
- ☕ *What Java version should I use?*
  - Gradle runs on any modern JDK (17+); the toolchain compiles with the `javaversion` set in `gradle.properties`.
- 🫙 *How do I nest a dependency in my jar?*
  - Declare it as `implementation(jarJar("group:artifact:version"))` in `build.gradle`, done.

## 💬 Have questions?
Join the [MDM (Modders de Minecraft) Discord](https://discord.gg/Unpet4xkKN) and ask whatever you want — that includes Java basics; nobody is a trashcan for not answering a _basic Java question_.

## 👥 Maintainers
- 🧑‍💻 SrRapero720

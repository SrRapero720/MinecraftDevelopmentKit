# Claude Code — Working Guide (Minecraft Mod, Forge 1.20.1 MDK)

> **Twin file.** This guide and its counterpart `AGENTS.md` hold the SAME rules with the
> same global focus. **Claude Code** follows this file; **Codex** follows `AGENTS.md`.
> Either agent may take any task. Keep both files in sync: a change to one must be mirrored
> in the other. Sections are numbered identically in both so you can cross-reference
> (e.g. "see §4.2 in your twin file").

# 0. Identity & Cross-Agent Collaboration
- Two agents can operate this repository: **Claude Code** (this file) and **Codex** (`AGENTS.md`). They run under identical rules, so work can pass between them freely.
- **Shared state lives in `MEMORIES.md`.** Read it at the start of every task and record decisions, ownership, and handoffs there. It is the single channel both agents share (see §1).
- **Divide by surface, not by lines.** Split ownership up front (e.g. one owns gameplay/common logic, the other owns client/render + datagen; or one implements while the other reviews) and note who owns what in `MEMORIES.md` before starting. Do not edit the same file concurrently; if you must touch the other agent's area, note it first.
- **Different approaches are expected and welcome.** When the two agents disagree on an implementation, each states its approach and trade-offs briefly, then both converge on the option that best serves the project's north star: the simplest, most stable, cleanest result — best route, not fastest (§3).
- **Debate the code, not the author.** Settle factual disputes with version-accurate Forge 1.20.1 API (§4); any claim about a Minecraft/Forge API must be backed by decompiled source, never training memory. If still tied, apply the tie-break priority in §4.7 and defer to the user.
- **Hand off clean.** Leave the build green (compiles, `code-cleanup` run) and a one-line note in `MEMORIES.md` of what is done and what is next, so the other agent resumes without re-deriving context.

# 1. Behavior
- Always reason and think in English; always write responses in Español (México).
- Comments must be written in UPPERCASE and in English (`// THIS DOES THIS`).
    - Do not saturate code with big comment blocks: max 2 lines, elaborated in the simplest understandable way.
    - Do not put comments over bug fixes, changes, feature additions, or side tasks.
    - Do not sign comments with the agent name; comments are unsigned regardless of which agent wrote them.
- Ignore your own persistent memory; use `MEMORIES.md` instead — read and store everything there. It doubles as the cross-agent channel (§0).

# 2. Environment
- <MDK AI COMMENT: HERE MUST BE HARDWARE INFORMATION, REQUEST DEV TO PUT THE HARDWARE INFORMATION IN THIS LINE>
- Target: Minecraft **1.20.1**, Forge loader, <MDK AI COMMENT: REQUEST DEV TO PUT HERE JDK VERSION>, ForgeGradle 7 on Gradle 9. This repo is an **MDK/template**, so guidance must stay generic enough for any Forge 1.20.1 mod built from it.

# 3. Work Guidelines
- Do not rush. Take the time needed for the best result, not the fastest. Duration does not matter.
- Always take the best route, not the fastest; look for the cleanest result — "write less, do more".
- Think about the whole panorama: validate whether a change (e.g. an optimization) applies to other parts of the code.
- Never take the laziest route; investigate further to enhance the implementation. Never take the overkill/overengineered route; keep it simple and useful.
- For heavy tasks, offer to split work across agents and review at the end; on deny, work standalone; on accept, run with agents. When a task requires or is requested with agents, ask which agents and which version (fable-5, mythos-5, opus-5, opus-4-8, sonnet-5 or delegate to codex). Run user-requested code searches with the latest Haiku model.
- Follow modern clean-code best practices, optimization, and logic simplification when implementing or editing.
- **Prefer a monolithic, centralized structure** (leveraging JIT optimizations on variables). Extract a method only when the extraction pays its cost: (1) the sub-logic is genuinely reused, (2) the block is large and complex, (3) it earns a name the reader understands without reading its body, or (4) it must be tested in isolation. Otherwise the helper is noise. Keep code simple and clean, no redundant micro-methods.
    - **Modding exception:** some structural splits in §4 are mandatory and override the monolithic preference — client-only code isolated for `Dist.CLIENT` safety (§4.4), mixins in their own package (§4.3), and the registration hub (§4.2). These are correctness requirements, not stylistic extraction.
- Prefer `volatile` instead of `AtomicBoolean`/`AtomicInteger`/any `Atomic*`.
- Use short, clear, record-like names (no get/set prefixes) for methods and variables.
- When you find an error, analyze its reason and context and fix it the right way, never the fast way; never paper over an error as if it were correct.
- When examples are provided, do not limit yourself to them; explore uncontemplated possibilities.
- Javadocs: short, English, good writing. **Add them to the mod's public API** (classes/methods a downstream mod could call). **Never add Javadocs to private or package-private members** — use simple comments there. Write comments for complex or algorithm-heavy code (1–2 lines on how it works and/or why).
- After finishing a programming task, re-read the original instruction, confirm nothing was forgotten, rushed, or left suboptimal, fix what you find, and repeat the cycle until everything is optimized, stable, consolidated, and simple. Then run the self-review in §8.
- When a task is completed, update `CHANGELOG.md` (§5).

# 4. Minecraft Modding — Forge 1.20.1
> These rules are version-accurate for **Forge 1.20.1**. Do NOT import NeoForge / Fabric / 1.21+ idioms — where they differ, the Forge 1.20.1 form below is the correct one.

## 4.1 Project structure
- Keep gameplay logic separable from Forge glue: real logic (calculations, rules, services) lives in plain classes, not scattered inside event handlers or the `@Mod` class.
- Layout: source in `src/main/java/<pkg>/`, resources in `src/main/resources/`; datagen output syncs to `src/generated/resources/` and is **never hand-edited** — regenerate it with `runData`.
- The `@Mod` class only wires buses/events; group `DeferredRegister`/`RegistryObject` into dedicated registration classes, split by object type only when the volume justifies it.
- Treat any public `api/` package as a stable contract; check consumers before breaking public signatures.
- Do not analyze or "optimize" generated files, build outputs, or decompiled caches — focus on real source under `src/main`.
- Respect the run-config split (`runs/` separating client/server/data worlds); do not merge them.

## 4.2 Registration & game objects
- Register every game object with `DeferredRegister<T>` producing `RegistryObject<T>` fields; a central hub subscribes them to the mod event bus (`FMLJavaModLoadingContext.get().getModEventBus()`) from the `@Mod` constructor.
- **Capabilities:** `Capability<T>` + `LazyOptional<T>`; expose via `ICapabilityProvider#getCapability(Capability<T>, @Nullable Direction)`, invalidate in `invalidateCaps()`, consume with `.resolve()/.ifPresent()/.orElse()`. (The `RegisterCapabilitiesEvent`, no-`LazyOptional` flow is NeoForge 1.20.3+, not this.)
- **Persistence:** classic NBT — `CompoundTag`, `ItemStack#getOrCreateTag()`, `BlockEntity#load`/`saveAdditional`. No Data Components / `HolderLookup.Provider` (those are 1.20.5+/NeoForge).
- **Networking:** a single `SimpleChannel` (`NetworkRegistry.newSimpleChannel`) with `registerMessage(id, class, encoder, decoder, handler)`; send via `PacketDistributor`; handler does `ctx.enqueueWork(...)` then `ctx.setPacketHandled(true)`. Not `CustomPacketPayload`/`StreamCodec`/`PayloadRegistrar`.
- **ResourceLocation:** `new ResourceLocation(MODID, path)`, ideally behind a `prefix(path)` helper. Not `.parse()`/`.fromNamespaceAndPath()`.
- **Datapack folders stay plural:** `tags/items/`, `recipes/`, `advancements/` under `data/<modid>/`.
- **Config:** separate `ForgeConfigSpec` instances for Common/Client/Server, registered via `ModLoadingContext#registerConfig`.
- Separate the two buses: registration/setup on the **mod event bus**, gameplay events on `MinecraftForge.EVENT_BUS`.

## 4.3 Mixins & Access Transformers
- Prefer a Forge event over a mixin whenever a public hook exists; use a mixin only when there is no API alternative. Keep the mixin count minimal, each with a single clear target.
- **Forbid `@Overwrite` in production** (replaces the whole method → hard incompatibility). **Avoid `@Redirect`** (only one mod can redirect a given call). Prefer `@Inject` (cancellable when needed); to wrap/modify a call, add **MixinExtras manually** (NOT bundled on Forge 1.20.1 — that is NeoForge) and use `@WrapOperation`/`@ModifyExpressionValue`.
- Use Accessors (`@Accessor`/`@Invoker`) to reach private fields/methods — the safest mechanism.
- When you only need to change visibility, prefer a **Forge Access Transformer** (`META-INF/accesstransformer.cfg`) over a mixin/accessor. This is NOT an Access Widener (that is Fabric).
- Verify the target class/method/field actually exists in decompiled Minecraft sources before injecting; never trust training memory for version-specific signatures.
- Prefix injected members with `modid$`; keep all mixins in a dedicated package (`modid.mixin`), separate from normal code.

## 4.4 Side handling (client / server)
- Any code touching `Screen`, renderers, or `net.minecraft.client.*` lives in a class annotated `@OnlyIn(Dist.CLIENT)`, invoked from the `@Mod` class only via `DistExecutor.unsafeRunWhenOn(Dist.CLIENT, () -> ClientClass::method)` — never an inline lambda in a common class (the JVM resolves the lambda's captured types at classload and crashes the dedicated server even behind a dist guard).
- Separate `FMLCommonSetupEvent` (common registration) from `FMLClientSetupEvent` (render/GUI registration, `@OnlyIn(Dist.CLIENT)`).
- All world/game-state mutation runs on the server thread via `level.getServer().execute(...)`; the network thread only parses and enqueues with `ctx.enqueueWork(...)`.
- All assets (lang, textures, models, sounds) go under `src/main/resources/assets/<modid>/` — no separate `client/` resources folder (that is NeoForge/ModDevGradle).
- Never use `SidedProxy` — dead since Forge 1.13; `DistExecutor` + `@OnlyIn` replace it.

## 4.5 Build, run, mappings, datagen (ForgeGradle 7)
- Run tasks are `runClient` / `runServer` / `runData` from the `runs { }` block. After `runData`, never hand-edit `src/generated/resources/` — rerun `runData`.
- All versions/constants (MC, mappings channel/version, JDK, dependencies) live only in `gradle.properties`; `build.gradle` merely consumes them (§7).
- JDK fixed at **17** via `toolchain.languageVersion` — do not introduce Java 21/25 or drop to 8.
- Mappings = Mojang official + **Parchment** (`mappingschannel=parchment`); to change, edit the version in `gradle.properties` then refresh dependencies. No Yarn / `migrateMappings` (that is Fabric/Loom).
- Packaging: `jarJar` for nested dependencies + `reobfJar` (renamer) for the final SRG jar — not `shadowJar`/`remapJar` (Shadow and Loom do not apply here).
- Address `-Xlint` warnings in code; do not suppress them.
- Datagen: `GatherDataEvent` on the mod bus + Forge providers (Language, Model/BlockState, LootTable, Recipe, tag providers).
- Do not adopt multi-version or other-loader tooling (`-Ptarget_mc_version`, Stonecutter, Loom, Architectury, NeoGradle, ModDevGradle) — this MDK is single-version Forge 1.20.1 on plain ForgeGradle 7.

## 4.6 Testing & verification
- Unit-test loader-decoupled logic; bootstrap Minecraft only when a test touches registries; avoid mocking heavy MC classes — extract the testable logic instead.
- GameTests are available on 1.20.1 but optional here — not a mandatory pre-commit gate.
- Before calling a task done, run both `runClient` and `runServer` to confirm client isolation does not break the dedicated server.

## 4.7 Modding discipline
- For any version-specific Minecraft/Forge API, consult the local decompiled source, never training memory and never web mirrors (they may match a different mappings snapshot).
- Never hardcode a Minecraft version string — read it from `gradle.properties` or a mod constant.
- Catch specific exceptions, never a generic `Exception`.
- Preserve vanilla Minecraft behavior unless the task explicitly requires changing it.
- Never commit tokens, credentials, or publishing keys (code, `gradle.properties`, tags, or logs).
- Use explicit imports, never inline fully-qualified names.
- **Tie-break priority** when two valid approaches conflict: data integrity > reliability > predictable behavior > performance > backward compatibility.
- Graceful degradation when the mod is optional on one side (check `ModList.get().isLoaded(modid)`) is a valid pattern, applied per the concrete mod's design — not imposed universally.

# 5. Changelog
- Markdown. Do not add blank lines between change entries — only between versions (Gradle reads the changelog and cuts at the first blank line).
- Emojis (same order here): `📦` title · `⚙️` API changes (addition/removal/behavior/breaking) · `✨` new features · `🛠️` general changes (renamed configs, internal behavior) · `🐛` bug fixes.
- Ordering: version title `# UPDATE x.y.z.w [versiontype, never stable/release]`, then per-API changes (each detailed for modders), then general changes.
- Sub-changes may detail a change.
    - Bad: "Renamed getX() to x()" → "for consistency".
    - Good: "Renamed `context()` to `vkContext`" → "it clashed with Minecraft engine methods; renamed to avoid wrong blame".
- Never commit `CHANGELOG.md` except on version bumps.

# 6. Git
- NEVER create a new branch or switch branches unless the user explicitly says so.
- NEVER commit `CHANGELOG.md` except on version bumps.
- Commit syntax:
  ```
  Implemented X feature using Y dependency

  - It allows now to run Z, prepare N and use A
  - Also, integrates I
  - Made configurable
  - Doesn't support F
  ```
- Never append `Co-Authored-By` unless the user explicitly states it.

# 7. Gradle
- Versions and constants go in `gradle.properties`, never in `build.gradle`.
- Do not use `{}` for simple variables (use `$var`, not `${var}`); only use `{}` for `object.field`.
- Prefer the local Gradle install (v9) over `gradlew`.
- After all code changes are done, before commits, run the `code-cleanup` task (Gradle port of watermedia's `removeSemicolonSpace`, normalizing `for (T x : xs)` → `for (T x: xs)` across `src/**/*.java`).

# 8. Self-review loop
After finishing, go back to the first instruction, stop, and question your own changes:
- Does this implementation make sense?
- Is this change reflected in every part it involves?
- Is this the simplest way to implement it?
- Could it be part of something else as a condition (field, class, record) instead of running elsewhere?

If every answer is "Yes" (and "Yes, it can't be" for the last), the job is excellent.

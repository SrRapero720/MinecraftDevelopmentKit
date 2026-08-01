# 🧰 MinecraftDevelopmentKit

[![CurseForge Downloads](https://img.shields.io/curseforge/dt/580555?style=for-the-badge&logo=curseforge&color=F16436)](https://www.curseforge.com/projects/580555)
[![CurseForge Version](https://img.shields.io/curseforge/v/580555?style=for-the-badge&logo=curseforge&color=F16436)](https://www.curseforge.com/projects/580555)
[![CurseForge Game Versions](https://img.shields.io/curseforge/game-versions/580555?style=for-the-badge&logo=curseforge&color=F16436)](https://www.curseforge.com/projects/580555)
[![Discord](https://img.shields.io/badge/Discord-MDM-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/Unpet4xkKN)

🌎 [English](README-EN_US.md) | **Español (MX)**

Este MDK es únicamente para **MinecraftForge**.<br>
Un MDK mejor documentado y con más información útil que el MDK oficial de MinecraftForge.

## 📦 Incluye
- ⚙️ ForgeGradle 7 (mavenizer + renamer) corriendo sobre Gradle 9
- 🧬 Ejemplos de mixins (refmaps conectados sin MixinGradle)
- 📖 Mappings de Parchment
- ☕ Introducción simple a Java
- 🫙 Dependencias Jar-in-Jar (plugin oficial `net.minecraftforge.jarjar`), funcionando en runs de desarrollo (classpath) y en producción (jar anidado + metadata)
- 🚀 Publicación a CurseForge y Modrinth (mod-publish-plugin)
- 🎛️ Todas las propiedades configurables centralizadas en `gradle.properties`

## 🔗 Usar otros mods como dependencias
El buildscript ya trae los repositorios que necesitas: [CurseMaven](https://www.cursemaven.com) (cualquier archivo de CurseForge como artefacto maven), [JitPack](https://jitpack.io) y Maven Central.

Los mods se publican **reobfuscados** (nombres SRG), pero tu entorno de desarrollo corre con mappings legibles. En ForgeGradle 7 el viejo `fg.deobf(...)` se reemplaza por `renamer.dependency(...)`, que desobfusca el jar a tus mappings:

```groovy
dependencies {
    // HARD DEPENDENCY: COMPILES AGAINST IT AND RUNS WITH IT IN DEV
    implementation renamer.dependency("curse.maven:jei-238222:5101366")

    // SOFT/OPTIONAL DEPENDENCY: COMPILE-TIME ONLY, GAME RUNS FINE WITHOUT IT
    compileOnly renamer.dependency("curse.maven:othermod-123456:1234567")
}
```

- 🧩 Las coordenadas de CurseMaven son `curse.maven:<slug>-<projectId>:<fileId>`; ambos IDs salen de la página del archivo en CurseForge.
- 📄 Gradle solo cubre el *build*; el *loader* también debe conocer la dependencia. Declárala en `mods.toml`:

```toml
[[dependencies.example_mod]]
    modId="jei"
    mandatory=true
    versionRange="[15.0.0,)"
    ordering="AFTER"
    side="BOTH"
```

- 🔒 `mandatory=true` hace que Forge se niegue a arrancar sin el mod (usa `false` para integraciones opcionales).
- 🖥️ `side` restringe dónde se exige la dependencia: `CLIENT`, `SERVER` o `BOTH`.

### 🧭 ¿Qué es `ordering` en mods.toml?
`ordering` le dice a Forge **cuándo carga tu mod respecto a esa dependencia** durante la construcción de mods y los eventos de ciclo de vida:

- ⏭️ `AFTER` — tu mod carga *después* de la dependencia. Úsalo en dependencias duras, para que sus registries y APIs ya existan cuando tu código las toque.
- ⏮️ `BEFORE` — tu mod carga *antes* de la dependencia. Útil cuando el otro mod debe reaccionar a cosas que tú registras.
- 🎲 `NONE` — te da igual; Forge elige cualquier orden.

Si te salen `NullPointerException`s o faltan entradas de registry solo cuando otro mod está instalado, un `ordering` mal puesto es el sospechoso de siempre.

## 🫙 Jar-in-Jar: anidar librerías en tu mod
Jar-in-Jar ("jarJar") empaqueta librerías de terceros **dentro** del jar de tu mod para que los usuarios no tengan que descargarlas aparte. Este MDK usa el plugin oficial `net.minecraftforge.jarjar`, ya conectado:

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

- 🧪 `implementation(...)` pone la librería en el **classpath de desarrollo**, así funciona cuando corres `runClient`.
- 📦 `jarJar(...)` anida el jar bajo `META-INF/jarjar/` con su `metadata.json` para **producción**.
- 🎯 `range` es metadata obligatoria: si dos mods anidan la misma librería, Forge elige la versión más nueva que satisfaga todos los rangos declarados y la carga **una sola vez**.
- 🔁 Para que sobreviva la reobfuscación, el artefacto final debe construirse desde la salida de la task `jarJar` — por eso `reobfJar` aquí renombra `tasks.named('jarJar')` y no el `jar` normal. Si reobfuscas el jar base, los jars anidados desaparecen en silencio.

MixinExtras viene anidado así en este MDK, para que tengas un ejemplo funcional de punta a punta.

## 🧬 ¿Qué son los mixins y cómo los creo?
[Mixin](https://github.com/SpongePowered/Mixin) es un framework de bytecode que inyecta tu código **dentro de las clases de Minecraft (o de otros mods) al momento de cargarlas**. Cuando Forge no tiene un evento o hook para lo que necesitas, los mixins son la herramienta estándar.

Crear uno lleva tres pasos:

1. ✍️ Escribe la clase mixin dentro del paquete de mixins (aquí `me.authorname.examplemod.mixins.impl`), anotada con la clase objetivo:

   ```java
   @Mixin(Minecraft.class)
   public class MinecraftMixin {
       @Inject(method = "openChatScreen", at = @At("HEAD"))
       private void inject$openChatScreen(String pDefaultText, CallbackInfo ci) {
           LOGGER.info("Chat is opened and you handle it with mixins");
       }
   }
   ```

2. 🗂️ Registra el nombre de la clase en la config de mixins ([`example_mod.mixin.json`](src/main/resources/example_mod.mixin.json)) bajo `mixins` (común), `client` o `server`.
3. 🏷️ Empaquetar la config: el atributo `MixinConfigs` del manifest y el refmap ya vienen **conectados** en este MDK (manifest del `jar` + `renamer.enableMixinRefmaps`), así que los pasos 1 y 2 son todo lo que haces.

- 💉 Anotaciones principales: `@Inject` (agrega código en un punto), `@Redirect` (reemplaza una llamada), `@Shadow` (referencia un miembro del objetivo), `@Unique` (agrega un miembro propio).
- 🧾 El *refmap* es un JSON generado al compilar que traduce tus nombres legibles a SRG para que el mixin aplique en producción; sin MixinGradle, este MDK lo genera y remapea con el plugin renamer — no configuras nada.
- ⚠️ Prefija los miembros `@Unique` y los métodos inyectores con tu modid (`example$campo`, `inject$metodo`) para no chocar con otros mods que toquen la misma clase.

### ➕ ¿Qué es MixinExtras y qué agrega?
[MixinExtras](https://github.com/LlamaLad7/MixinExtras) es una librería **encima de Mixin** enfocada en expresividad y compatibilidad entre mods. Los `@Redirect`/`@ModifyConstant` de Mixin son *exclusivos*: dos mods redirigiendo la misma llamada truenan. Los inyectores de MixinExtras se **encadenan**:

- 🪢 `@WrapOperation` — envuelve una llamada/acceso a campo y te da un `Operation<T>` para invocar el original; varios mods pueden envolver el mismo objetivo.
- 🔀 `@ModifyExpressionValue` / `@ModifyReturnValue` — ajustan una sola expresión o valor de retorno sin reemplazar la instrucción completa.
- 🚦 `@WrapWithCondition` — omite una llamada condicionalmente, también encadenable.
- 📌 `@Local` / `@Share` — capturan locales por tipo/nombre y comparten valores entre inyectores sin ordinales frágiles de la LVT.

Este MDK ya lo pone en el annotation processor + classpath y anida `mixinextras-forge` vía jarJar, así que puedes usarlo de una vez.

## 📝 Cómo redactar changelogs
A nivel semántico, el [`CHANGELOG.md`](CHANGELOG.md) de este MDK es demostrativo y sigue este formato:

- 🏷️ Título de versión: `# 📦 UPDATE x.y.z.w [alpha|beta]`, la versión más nueva siempre arriba.
- ⚙️ Primero los cambios por API (adiciones, eliminaciones, breaking changes), detallados para modders.
- ✨ Después las features nuevas, 🛠️ los cambios generales y 🐛 los bug fixes, en ese orden.
- 🪜 Se permiten sub-entradas para justificar o detallar un cambio — explica el *por qué*, no solo el *qué*.

A nivel técnico, la publicación consume el archivo automáticamente:

```groovy
// CHANGELOG = EVERY LINE OF CHANGELOG.md UP TO THE FIRST EMPTY ONE
def getChangelogText() {
    return file('CHANGELOG.md').readLines('UTF-8').takeWhile { !it.isEmpty() }.join('\n')
}
```

- ✂️ El texto se corta en la **primera línea vacía**, y ese bloque es lo que mod-publish-plugin sube a CurseForge/Modrinth.
- 🚫 Por lo tanto: nada de líneas vacías *dentro* del bloque de una versión; líneas vacías solo *entre* versiones. Rompe esa regla y publicas medio changelog.

## 🐘 ¿Por qué instalar Gradle localmente?
El wrapper (`gradlew`) descarga una distribución completa de Gradle **por versión, por máquina** — con varios proyectos de mods terminas con gigas de distribuciones duplicadas y daemons fríos por todos lados.

- ⚡ Una instalación local (Gradle 9+) comparte una sola distribución y un daemon caliente entre todos tus proyectos: arranques más rápidos, menos descargas, menos disco.
- 🧰 Solo escribes `gradle build` donde sea, incluso en un clone recién hecho y sin red.
- 🤝 Ambos conviven: deja el wrapper para CI y reproducibilidad, usa `gradle` para el día a día. Este MDK mantiene el wrapper y la instalación local en el mismo major (Gradle 9) para que el comportamiento sea idéntico.

## 🤖 IA como copiloto
Pocos modders han usado IA para modding de Minecraft hasta ahora, y se desconoce su efectividad real trabajando con **código obfuscado en versiones debajo de la 26.1** — ahí abajo el juego se distribuye obfuscado y el desarrollo depende de mappings, así que una IA puede alucinar nombres o mezclar sets de mappings.

Aun así, este MDK trae los archivos gemelos `CLAUDE.md` y `AGENTS.md` para que las herramientas de IA hagan trabajo de **copiloto** (no MS Copilot — copiloto a secas) al momento de programar: le dan a la IA contexto sobre la toolchain, las convenciones y los detalles finos de esta plantilla para que asista en lugar de adivinar. Ambos comparten las mismas reglas — `CLAUDE.md` para Claude Code, `AGENTS.md` para Codex — e incluyen un protocolo entre agentes para que ambos dividan tareas y debatan una implementación entre sí.

## ❓ FAQ
- 🎮 *¿Esto funciona para la versión `X` de mods?*
  - Esta rama apunta a 1.20.1; revisa las otras ramas para versiones anteriores.
- ☕ *¿Qué versión de Java debo usar?*
  - Gradle corre con cualquier JDK moderno (17+); la toolchain compila con el `javaversion` definido en `gradle.properties`.
- 🫙 *¿Cómo anido una dependencia en mi jar?*
  - Declárala como `implementation(jarJar("group:artifact:version"))` en `build.gradle`, listo.

## 💬 ¿Tienes preguntas?
Únete al [Discord de la MDM (Modders de Minecraft)](https://discord.gg/Unpet4xkKN) y pregunta lo que quieras — eso incluye lo básico de Java; nadie es un bote de basura por no responder una _pregunta básica de Java_.

## 👥 Mantenedores
- 🧑‍💻 SrRapero720

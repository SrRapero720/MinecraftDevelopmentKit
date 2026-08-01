# 📦 UPDATE 1.0.0.2 [beta]
- ⚙️ ExampleAPI: Renamed `context()` to `vkContext()`
  - It clashes with Minecraft's engine methods, return types are different and allowed by JVM, just renamed to avoid wrong blames
- ⚙️ ExampleAPI: Added `ExampleRegistry#entries()` exposing an immutable view of registered entries
- ✨ Added ruby block and item with models, tags and lang entries
- 🛠️ Creative tab icon now uses the ruby item
- 🐛 Fixed config values not applying after in-game reload

# 📦 UPDATE 1.0.0.1 [beta]
- ⚙️ ExampleAPI: Removed deprecated `ExampleEvents#onLoad`
  - Use `ExampleEvents#setup` instead, fired at the same lifecycle point
- ✨ Added example handshake packet with a client-bound handler
- 🛠️ Registration migrated to `RegisterEvent` following the 1.20.1 registry API
- 🐛 Fixed dedicated server crash when reaching client-only classes

# 📦 UPDATE 1.0.0.0 [alpha]
- ✨ Initial release with example block, item and creative tab
- 🛠️ Publishing preconfigured for CurseForge and Modrinth

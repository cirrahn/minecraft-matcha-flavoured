# Contributing

- Use [packwiz](https://packwiz.infra.link/tutorials/creating/getting-started/) and pin exact Modrinth versions. Check dependencies and client/server sides before updating.
- Update `pack.toml`'s version and run `packwiz refresh` after changing pins or shared defaults. Do not normalise line endings afterwards; the index hashes must match the files.
- Test updates on a disposable client and server using `packwiz serve` before publishing. Back up the server before gameplay or world-generation changes.
- Install Continents and Streams Reflowing before generating a world. Update Minecraft/Fabric launcher components separately from packwiz.
- Resource pack priority is defined in `config/resourcepackoverrides.json`. Complementary Reimagined is enabled by default, with shader clouds disabled in favour of Better Clouds, and sky-only water reflections to avoid leaf particle artefacts. Keep `preserve = true` on Iris and shader settings, adjusting filenames and the default selection when updating shader versions.
- Keep personal settings, server addresses, runtime files, and local deployment/QA tooling out of Git.

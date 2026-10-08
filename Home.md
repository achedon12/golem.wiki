<p align="center">
  <img src="https://github.com/achedon12/golem/raw/main/.github/assets/banner.svg" alt="Golem: integration tests for PocketMine-MP plugins" width="100%">
</p>

**Golem** tests your PocketMine-MP plugin the way your players use it: one command boots a real
server, loads your plugin from source, spawns simulated players that join, chat, run commands,
click forms and break blocks, then checks what happened.

```bash
composer require --dev achedon12/golem
vendor/bin/golem init
vendor/bin/golem
```

> 📚 This wiki documents Golem **v0.7.0**, the latest release. [Older versions](Versions)

## Guide

- **[Getting started](Getting-Started)**
- **[Writing tests](Writing-Tests)**
- **[Golems](Golems)**
- **[Assertions](Assertions)**
- **[Server plugin](Server-Plugin)**
- **[Fuzzing](Fuzzing)**
- **[Benchmark](Benchmark)**
- **[Mutation testing](Mutation-Testing)**
- **[Compatibility](Compatibility)**
- **[Dashboard](Dashboard)**

## Reference

- **[Configuration](Configuration)**
- **[Continuous integration](Continuous-Integration)**
- **[How it works](How-It-Works)**

## Elsewhere

- 🌐 [Website](https://achedon12.github.io/golem/), the same documentation with search
- 📦 [Packagist](https://packagist.org/packages/achedon12/golem)
- ✅ [GitHub Action](https://github.com/marketplace/actions/golem-pocketmine-mp-tests)
- 📝 [Changelog](https://github.com/achedon12/golem/blob/main/CHANGELOG.md)
- 💬 [Discussions](https://github.com/achedon12/golem/discussions), for questions and ideas

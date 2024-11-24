# Overview

Most Veil featuures can

All veil resources should be located in the `assets/modid/pinwheel` folder. Specific assets are in subfolders of the
main pinwheel folder.

The exception is Quasar particles, which are located in the `assets/modid/quasar` folder.

# Getting Started

The latest version can be found in the Veil [README](https://github.com/FoundryMC/Veil/blob/1.20/README.md) or
directly from [Jared's Maven](https://maven.blamejared.com/foundry/veil/).

### Neoforge

```groovy
repositories {
    maven {
        name = 'BlameJared Maven (CrT / Bookshelf)'
        url = 'https://maven.blamejared.com'
    }
}

dependencies {
    implementation fg.deobf("foundry.veil:veil-neoforge-${project.minecraft_version}:${project.veil_version}") {
        exclude group: "maven.modrinth"
    }
}
```

### Fabric

```groovy
repositories {
    maven {
        name = 'BlameJared Maven (CrT / Bookshelf)'
        url = 'https://maven.blamejared.com'
    }
}

dependencies {
    modImplementation("foundry.veil:veil-fabric-${project.minecraft_version}:${project.veil_version}") {
        exclude group: "maven.modrinth"
    }
}
```

### Common

```groovy
repositories {
    maven {
        name = 'BlameJared Maven (CrT / Bookshelf)'
        url = 'https://maven.blamejared.com'
    }
}

dependencies {
    implementation("foundry.veil:veil-common-${project.minecraft_version}:${project.veil_version}") {
        exclude group: "maven.modrinth"
    }
}
```

# Veil Features

- [Veil Events](Events)
- [Shader Modifications](ShaderModification)
- [Custom Shaders](Shader)
- [Custom Framebuffers](Framebuffer)
- [Data-Driven Render Types](CustomRenderType)
- [Render Type Stages](RenderTypeStage)
- [OpenCL](OpenCL)
- [Post-Processing](PostProcessing)
- [Animations](Animations)
- [In-world Tooltips](InWorldTooltips)
- [Colors](Colors)
- [Easings](Easings)
- [Poses and custom code-based Animations](Poses)
- [Quasar](Quasar)

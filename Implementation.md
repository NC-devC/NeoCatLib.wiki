1)Create folder called "libs" in your project directory(where build.gradle located)

2) build.gradle:

First we need to add libs folder as a repository:

**repositories {**
    **flatDir {**
        **dir 'libs'**
    **}**
**}**

Secondly you can simply implement API by add this line to dependencies:

**implementation fg.deobf("net.nc.neocatlib:neocatlib:${minecraft_version}-${neocatlibver}")**

So, it would look like:

**dependencies {**
    **// NeoCatLib**
    **implementation fg.deobf("net.nc.neocatlib:neocatlib:${minecraft_version}-${neocatlibver}")**
**}**

3)gradle.properties

By default, in forge 1.20.x there are a line:

**minecraft_version=1.20.2**

So, if you don't have this line then add it.

Also add it:

**# NeoCatLib**
**neocatlibver = version**

Instead of version you need to use neocatlib version. You can view it in releases page of this repository.
Example:
**# NeoCatLib**
**neocatlibver = 1.0.0**
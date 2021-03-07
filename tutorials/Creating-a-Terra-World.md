```diff
! This section is incomplete !
```

> This guide is intended for the **Bukkit** version of Terra. Guides will be written for other platforms once they
> mature.

###### SECTIONS
[How Bukkit handles Terra worlds](#how-bukkit-handles-terra-worlds)

* [The Generator ID Format](#the-generator-id-format)

[Setting up a Terra World](#setting-up-a-terra-world)

Setting a Generator Through a World Manager

Multiverse Core

Setting a Generator Through bukkit.yml

### How Bukkit handles Terra worlds

Within the Bukkit version of Terra, the management of what worlds will use Terra generation is handed off to the
Bukkit API, meaning that controlling which worlds you would like to be Terra worlds will be configured externally
outside of Terra.

Bukkit uses the concept of *generator ID*s to dictate which worlds will use what generators, which is what this guide
will be centered around configuring.

#### The Generator ID Format

For each [Configuration Pack](./Config-Packs), Terra will assign a Bukkit generator ID with the format
`Terra:<PACK ID>`. for example the default pack with the ID `DEFAULT` will have a *generator ID* of `Terra:DEFAULT`.

###### NOTE

>The `<PACK ID>` portion of the generator ID is **case sensitive** meaning that your capitalization within the generator
ID must match that of the pack ID!

### Setting up a Terra World

When working with worlds on a Bukkit server, the main methodologies can be split into two categories: using a *world
manager* (which is a separate plugin that is designed to well.. manage worlds) - or - directly through Bukkit.
Both methods have their own advantages which we will cover in each section.

###### TIP

>Terra comes pre-packaged with a default pack, which does not require a download/install. **If this is your first time
using Terra** then we suggest using the default, which uses the ID `DEFAULT`.

#### Setting a Generator Through directly through Bukkit

If you are not using a world manager, then you will have to manually set up the generator for a world through the `bukkit.yml` configuration file. This can be found within your server root (the folder that all your server files are contained in). Something to note is that *without a world manager, you cannot create new worlds!*. The process goes as follows:

1. Stop your server if it is already running.

2. Open the `bukkit.yml` file with any text editor.

3. **Add** the following lines to the end of the file, replacing the placeholders with the relevant information:

    ```yaml
    worlds:
      <WORLD NAME>: # The name of the world folder.
        generator: <GENERATOR ID> # Specifying the generator Bukkit should use for the world.
                                  # For example the default pack would be Terra:DEFAULT
    ```

4. Start your server back up.

If you have already done this process before and wish to set up another world with a generator, you can simply add it to the `worlds` key like so:

```diff
 worlds:
   already_configured_world_name: 
     generator: Terra:EXAMPLE_PACK_1
+  <NEW WORLD NAME>: 
+    generator: <NEW GENERATOR ID>
```

Which will look like this once done:

```yaml
worlds:
  already_configured_world_name:
    generator: Terra:EXAMPLE_PACK_1
  newly_configured_world_name:
    generator: Terra:EXAMPLE_PACK_2
```

#### Setting a Generator Through a World Manager

Most world managers will have their own methods of setting / changing the generator for a world, however some may not
support the use of custom generators. Please refer to either the documentation or support for your preferred manager
before consulting the Terra discord!

Since there are many different plugins with their own process we won't be covering all of them. We recommend 

##### Multiverse Core







> If you're using Terra as a **Fabric mod**
GUI world creator


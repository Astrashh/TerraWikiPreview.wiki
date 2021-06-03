This guide will outline the process of creating a new Terra configuration pack from scratch. If you haven't already, check out [Config Packs](./Config-Packs) for more information about config packs before continuing.

- [Preparation](#preparation)
    - [Setting Up Your Test Environment](#setting-up-your-test-environment)
      - [Enabling Debug Mode](#enabling-debug-mode)
      - [Accessing Console](#accessing-console)
    - [Picking a Text Editor](#picking-a-text-editor)
      - [Recommended Editors](#recommended-editors)
- [Setting up a New Pack](#setting-up-a-new-pack)
  - [Creating the Files](#creating-the-files)
      - [Let's Recap](#lets-recap)
    - [Onwards!](#onwards)

While Terra has a very intuitive config system, this does **not** mean creating a decent config is a simple task!
Procedural world generation contains a lot of moving parts and can get quite complex depending on in-depth you want to get. This guide will provide a foundation of knowledge required to build your own world generator in Terra from scratch, while remaining as beginner friendly as possible. If you get stuck at any stage, or need some clarification, be sure to
**ask for help** if you need it! We'll be happy to help you in our [Discord server](https://discord.gg/PXUEbbF).

# Preparation

This section goes over the basic setup preceding actual config pack development, including setting up a test server / client and an appropriate development workspace.

### Setting Up Your Test Environment

Before beginning development on a new pack, you will need a suitable server or client to test with. We recommend using a [Fabric](https://fabricmc.net/) client to develop config packs on, however this choice is up to you. You can refer to the [Quick Start Guide](./Quick-Start-Guide) to find instructions on how to set up Terra for each platform.

```diff
! Do not follow the following steps on any live production environment !
```

#### Enabling Debug Mode

Once you have Terra running on your platform of choice, you will need to enable debug mode in order to access the relevant development tools.

To enable debug mode, you must first navigate to the Terra configuration file named `config.yml`. This will be located inside a subdirectory contained inside your client / server directory *(You should already know where this is if you have already installed Terra!)*. The location will depend on what platform your test server / client is running on:

* Forge & Fabric - `/config/Terra/`

* Bukkit - `/plugins/Terra/`

Once you have located the Terra configuration file, open in a text editor, and set debug to true like so:

```yaml
debug: true
```

#### Accessing Console

Once you have enabled debug mode, you should also ensure you have access to your console. Again this will be dependent on the platform you're running Terra on, as well as the launcher or wrapper you start it from. We won't be covering how to find the console on every platform as that is outside the scope of this guide.

<details>
<summary><u>Mojang Minecraft Launcher</u></summary>

1. Start the launcher and navigate to the settings page by clicking on this button in the bottom left:

    <img src="images/pack-dev/mojang-launcher/settings.png">

2. Enable displaying the output log on game startup here:

    <img src="images/pack-dev/mojang-launcher/open_output_log.png">

3. A window with the console log will now open when you start Minecraft.

</details>

<details>

<summary><u>MultiMC Launcher</u></summary>

1. Open up the MultiMC settings window

2. Enable console log display on launch:

    <img src="images/pack-dev/multimc-launcher/settings_enable_console.png">

3. A window with the console log will now open when you start Minecraft.

</details>

### Picking a Text Editor

When developing config packs, a text editor will be the main tool you'll use, so it's important that you use a suitable one for the job. You're free to use any text editor you're comfortable with, but we *highly* suggest using one with the following features:

<details>

<summary><u>YAML Syntax Highlighting</u></summary><br>

> Having syntax highlighting in a text editor will make understanding and writing configs much easer, as you will be able to tell at a glance how things are structured. To emphasize the point, here is a comparison of a config with and without syntax highlighting:
> 
> `Syntax Highlighting | No Syntax Highlighting`
>
> <img src="images/pack-dev/editor/yaml_syntax_highlighting_comparison.png" width="75%">

</details>

<details>

<summary><u>Built In File Explorer</u></summary><br>

> Using a text editor which lets you open entire folders as projects rather than just individual files will make pack development more streamlined and convenient. The ability to quickly swap between configs, view your pack hierarchy at a glance, and manage subdirectories within your text editor is a must if you want to get things done conveniently. This will save you plenty of time not having to manage both an external file explorer on top of text editor tabs and or instances.
> 
> <img src="images/pack-dev/editor/file_explorer.png" width="40%">

</details>

#### Recommended Editors

- [**VSCode**](https://code.visualstudio.com/)

- [**IntelliJ IDEA Community Edition**](https://www.jetbrains.com/idea/download/)

# Setting up a New Pack

A Terra configuration pack at minimum will need two basic files in order to load correctly - a **Pack Manifest**, and a **Biome Configuration**.

###### PACK MANIFEST

A pack manifest defines some necessary information in order for a pack to load - including the name / ID of the pack used to set the world generator, and the instructions for biome placement for any given world set to generate with the pack.

###### BIOME CONFIGURATION

A world will require *at least one biome* to generate terrain. A biome in Terra is defined in a biome configuration, which is just fancy lists of characteristics that tells Terra how to generate said biome.

## Creating the Files

1. *First we will need to **create a folder** that will store all the files for the pack.*

   * Navigate to your packs directory, this will be contained in the Terra directory (covered in [Enabling Debug Mode](#enabling-debug-mode)) under the name `packs`.
   * Once you have navigated there, create a new folder and name it `tutorial` - this name is not important and could be anything you'd like it to be, however for the sake of explanation we will use the name `tutorial`.

        > You should now have a folder with the following path:
        >
        > * Forge & Fabric - `/config/Terra/packs/tutorial`
        > 
        > * Bukkit - `/plugins/Terra/packs/tutorial`
        >
        > From now on we will refer to this folder as the **pack directory**.

2. *Now that we have a pack directory, we will need to **create a pack manifest**.*

    * Create a new text file within your pack directory called `pack` with the extension `.yml` - this file is your pack manifest.

    * Open the pack manifest in your [editor of choice](#picking-a-text-editor) and add the following lines to the file:

        ```yaml
        id: <Pack Name>
        ```
    
        > If your editor has a [built-in file explorer](#picking-a-text-editor), then you can simply open the pack directory as a project instead of opening each individual file.

    * Replace `<Pack Name>` with whatever you'd like to use as a pack ID. It's convention to use all uppercase characters, and use underscores `_` instead of spaces. For this guide we will use the ID `TUTORIAL`.

        Here is an example of what that might look like:

        ```yaml
        id: TUTORIAL # It's convention to use uppercase for IDs
        ```

        *Optionally*, you can also add yourself as an author, as well as specify a version for your pack like so:

        ```yaml
        id: TUTORIAL
        author: Astrash # Optional
        version: 1.0.0  # Optional
        ```

        > You should now have a file called `pack.yml` inside your pack directory, which contains a pack ID, and optionally an author and or version.

###### A NOTE ON YAML

> [YAML](https://en.wikipedia.org/wiki/YAML) is the main file format Terra uses for configuration files.
>
> A 'YAML file' simply refers to a text document with one of the extensions `.yml`/`.yaml`, which contains contents that abide by the [YAML spec](https://yaml.org/spec/). In Terra we only use the `.yml` extension for YAML files, which are also generally referred to as 'config files'.

---

1. *Now we will need to **create a biome configuration** so our generator will have a biome to generate.*

    * Create a new folder within your pack directory called `biomes`.
  
    * Within the new `biomes` folder, create a new config file([?](#a-note-on-yaml)) with a name of your choice. This file is your *biome configuration*. The file name of a biome configuration doesn't matter (aside from the extension) but generally you'll want to name it after the name of your biome for organization - for this tutorial we will call the file `first_biome.yml`.

    * Add the following lines to your biome configuration:

        ```yaml
        id: <Biome Name>
        vanilla: <Vanilla Biome ID>
        noise-equation: "-y + <Base Height>"
        palette:
        - "BLOCK:minecraft:<Block ID>": 255
        ```

    * **Replace the placeholders** (the things surrounded by angle brackets `< >`) with the relevant information. You're free to use whatever parameters you'd like, but if you need some reference, here is an example with explanations of what each parameter does:

        ```yaml
        id: FIRST_BIOME
          # The ID of your biome.
          # (This is similar to the pack ID in regards to naming conventions)
        
        vanilla: PLAINS
          # A vanilla biome ID.
          # You can find a list of valid biome IDs on the minecraft wiki:
          # https://minecraft.fandom.com/wiki/Biome#Biome_IDs

        noise-equation: "-y + 64"
          # The mathematical equation that determines the shape of terrain.
          # How exactly this works is a more advanced topic we will cover later on.
          # For now, just know this equation will generate flat land at Y = 64.

        palette:
          # A list of blocks that the terrain in the biome will consist of.
          # In this case, Terra will generate stone everywhere there is land below Y = 255.
          - "BLOCK:minecraft:stone": 255
        ```

2. Duplicate an existing pack to serve as a template:

    1. Navigate to the packs directory located at `plugins/Terra/packs`

    2. Extract the contents of the `default.zip` directory into a new folder.

        ###### TEMPLATE PACK

        > Alternatively you can use the template configuration pack provided by Astrash, which provides minimal
        configurations and annotated explanations. The GitHub repository can be found
        [here](https://github.com/Astrashh/TerraTemplatePack).

    3. Rename this new folder whatever want, this tutorial will call the new config folder `example`.

3. Open the new pack directory in a text editor of your choice.

4. Set up an ID for your new pack:

    1. In your text editor, open up `pack.yml`, found in the root directory of the new config pack.

    2. Within `pack.yml`, Change the `id` to the ID you wish to assign your
config, as well as the `author` to your username like so:

    ```yaml
    id: EXAMPLE_ID
    # Replace 'EXAMPLE_ID' with your desired pack ID

    author: dfsek
    # Replace 'dfsek' with your username
    ```

6. Configure your test server's world to use the new config as a generator:
    1. Open `bukkit.yml` (Found in the root of the server).

    2. Assign your new generator to the default world  by **adding the following lines to the
    end of the file**:

    ```yaml
    worlds:
      <LEVEL NAME>: # The name of this can be found in the 'server.properties' under
                    # the 'level-name' key. By default, level-name is set to 'world'.
        generator: Terra:EXAMPLE
        # Replace 'EXAMPLE' with the ID of your config.
    ```

7. Stop your test server, delete the `world` folder, and start your server again. Your test server will now be using
your new config pack!

#### Let's Recap

* You now have a copy of the default / template config, called `EXAMPLE`.

* The pack is running on your test server, and the default world is assigned to the
generate using the pack.

* You have a workspace in a [suitable text-editor](#editor-tip) set up to work on this new config.

### Onwards!

Once you have successfully set up your own Terra config pack, you may continue to the
[Configuring Your Pack](./Configuring-Your-Pack) page, where we will cover pack configuration.

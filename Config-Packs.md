#### What exactly is a config pack?

Config packs are a group of configuration files define a Terra world generator. These configuration files are YAML based, and define all the necessary components to create a
complete world generator with Terra. Users may install multiple config packs simultaneously, allowing the use of multiple Terra-based generators on the same server.

#### How do I install a pack?

Config packs can be installed similarly to resource packs, which is a fairly straight forward process. First, download your config pack, and place it in the 
directory `plugins/Terra/packs/`, this is where all Terra config packs will be located, including the `DEFAULT` pack which is automatically installed with Terra.

> NOTE - A pack can be either contained inside a simple folder, or within an archive such as a .zip file.

Once your pack is installed, you should verify that it has loaded correctly:

* If your server **is not** running, simply start it up, and check the start up message in console, which will let you know which packs have loaded in.
* If your server **is already** running, then simply enter the command `/terra reload` and check console.

If your pack has loaded correctly, then you should see this message in console:
```
[XX:XX:XX INFO]: [Terra] Loading config pack "<PACK NAME>"
[XX:XX:XX INFO]: [Terra] <PACK NAME> <PACK VERSION> by <AUTHOR> loaded in XXXX.XXXXms.
```

###### TROUBLESHOOTING

If your pack failed to load, console will display an error message outlining why the pack failed to load. Be sure to read through the error and double check if you have made a mistake anywhere.

> If you're unzipping a pack into a folder, ensure that pack.yml is contained within that folder, and not nested inside another folder like so:
> ```diff
> + CORRECT
> <PACK NAME>/pack.yml
> 
> - INCORRECT
> <PACK NAME>/<FOLDER>/pack.yml
> ```

If you are unable to install the pack, and have attempted to fix any issues, please feel free to shoot us a message on our [Discord server](https://discord.gg/PXUEbbF) and provide any relevant error logs!



Pro Tip: Terra comes pre-packaged with a default config. To use the default config without needing to download/install
any other config packs, set the Generator ID to `Terra:DEFAULT`.


#### What if I don't want to configure everything myself?
Simple, use Config packs! Config packs contain everything that defines how Terra will generate a world, packaged up neatly into one bundle. The base plugin includes the `DEFAULT` config pack which contains a basic framework for config developers, but is also suitable for use as is. Servers can also run several packs at a time, with as many worlds able to use any installed pack as you'd like! Check out [Config Packs](./Config-Packs) for more information.

#### How can I make my own pack?
If you wish to work on making your own config pack, take a look at our [Creating a Pack](./Creating-a-Pack) guide which outlines everything you need to know to get started creating your own customized Terra worlds.



#### Creating a Custom Config Pack
To use Terra to its full potential, you will probably want to create a custom config pack. 
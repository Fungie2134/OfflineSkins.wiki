Using it is easy, just put it in the **mods** folder of the client, with forge installed, and start the game !

There is a config file to set the server's adress, named **offlineskins.cfg** in the **config** folder.
It looks like that, and must be modified with minecraft closed.

    # Configuration file
    
    client {
        # [default: https://crafatar.com]
        S:CustomProvider=https://crafatar.com
        B:useCrafatar=true
        B:useCustomProvider=true
    }

The default server is crafatar.com, which lead us to the default skins for the player, not what is wanted if you're here. So replace this address with your own (http and https support), example : 

    # Configuration file
    
    client {
        # [default: https://crafatar.com]
        S:CustomProvider=http://example.com
        B:useCustomProvider=true
    }

Considering the username "Example".
The skin will be searched at this address : _http://example.com/skins/Example_

Skins file must be in a "skins" folder on the root folder of your website, containing players skins without the ".png" extension. 

The cape is retrieved the same way : _http://example.com/capes/Example_

I think you understood, but, here's how your server folders should look like : 
("/" here is the root folder of your website)

- /skins/(put skins here)
- /capes/(put capes here)

Something like that is possible : 

- /server/skins/(put skins here)
- /server/capes/(put capes here)

In this case the used address would be _http://example.com/server_

**_Hope you enjoy this fork !_**
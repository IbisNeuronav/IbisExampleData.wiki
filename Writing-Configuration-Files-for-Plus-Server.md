We use two sets of configuration files. One set **IbisPlusConfigFiles** consists of files read by IBIS, the other one **PlusConfigFiles** is read by Plus Server. All configuration files are in XML format.

# IBIS Configuration Files 
IBIS configuration files are stored in $HOME/.ibis/PlusToolkit/IbisPlusConfigFiles. They cosist of 3 sections: Servers, Tools and Association. Image 1 shows an example of such configuration file.

![configibis](https://user-images.githubusercontent.com/19712227/133125494-83cffc18-4453-4e8b-9a1d-7cbbbe1b0594.png)

            Image 1.

Lines 3 to 13 form Servers section.

Line 5 declares number of available servers.
Every server is described in Element_x section:
* server name
* address IP
* port number
* automatic start ( 0 or 1 )
* automatic connection ( 0 or 1 )
* name of the Plus Server config file, that file must be placed in $HOME/.ibis/PlusToolkit/PlusConfigFiles



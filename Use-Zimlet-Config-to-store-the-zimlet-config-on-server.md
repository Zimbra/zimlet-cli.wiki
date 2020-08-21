With CLI version 11.7.0 and Modern UI version 3.13.0, a feature to store the zimlet configuration on the server was added. This allows the zimlets to define the properties that can be stored on the server (in LDAP).

The exact syntax documented here https://wiki.zimbra.com/wiki/Zimlet_Developers_Guide:Zimlet_Configuration_File_Reference is supported.

The developer needs to create a file named `config_template.xml` at the root of the repository to add any configuration which needs to be stored on the server.

Example config:

````
<zimletConfig name="<zimlet-name>" version="<zimlet-version>">
    <global>
        <property name="configPropertyName">valueOfConfig</property>
    </global>
</zimletConfig>
````

The above example stores a global config on the server when the zimlet gets deployed on the server. This configuration can be updated later on after installing the zimlet on the server, by following the guide here https://wiki.zimbra.com/wiki/Zimlets,_Setting_Up

This configuration is made available to the UI in the `accountInfo` query, in `data.accountInfo.zimlets.zimlet` which is an array of all the zimlets enabled for the logged-in user, which can be traversed to find the required zimlet and read `zimletConfig` from that zimlet's data. That gives us access to the config stored by the zimlet on the server - in the zimlet.

With this CLI and ModernUI release, `useAccountInfo` hook is also added which allows the zimlets to read the account info query.
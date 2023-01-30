We assume that you have already installed dynamp, and it's fully working.
The aim of this tutorial is to serve the dynmap map while your server is offline.

### Setup
You will need to tweak your configuration :
- [Dynmap] Change your configuration (plugins/dynmap/configuration.txt) Do Step 1 & Step 2 of [External-Webserver-Basics](https://github.com/webbukkit/dynmap/wiki/External-Webserver-Basics) 
   - ⚠️ Attention ⚠️
Chat will not work when hosted by mcsleepingserverstarter. 
You can change your configuration file (plugins/dynmap/configuration.txt) under JsonFileClientUpdateComponent section to disable it.
```yaml
allowwebchat: false
```
- [mcsleepingserverstarter] You will also need to set mcsleepingserverstarter to use dynmap [Settings](https://github.com/vincss/mcsleepingserverstarter#%EF%B8%8F-settings) :
```yaml
webPort: 9696
webStopOnStart: false 
webServeDynmap: true 
```

For a full compatible version, you can use an external server. [External-Webserver-Basics](https://github.com/webbukkit/dynmap/wiki/External-Webserver-Basics) 
how to install

## OBS Studio

**Import Profile:**
Profile is settings and stuff
Audio Video Settings
Output Settings
Hotkeys

Profile > Import

```
stream-template/OBS/Profile
```

**Import Scenes:**

Scene Collection > Import

```
stream-template/OBS/Scene Collection/OBS_TEMPLATE__Twitch__1080.json
```

### Graphics 
**Import Graphics:**

Run a search and replace on `/STREAM-TEMPLATE/OBS/Scene Collection/OBS_TEMPLATE__Twitch__1080.json`

- search for 
```
C:/Users/USERNAME/STREAM-TEMPLATE
```
 - replace with your username 
```
C:/Users/YOUR_USERNAME/STREAM-TEMPLATE
```

or

Go to the `SOURCES` scene in OBS and manually change location for all the files to match your folder location

eg.
```
c:/Users/USER/stream-template/IMAGES/OBS/*.svg
```
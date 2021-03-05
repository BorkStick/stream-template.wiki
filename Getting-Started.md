Getting started 

## [Install](https://github.com/BorkStick/stream-template/wiki/Install)
## Use

things to do once its installed
- make sure source files are in the right spots 
- add camera
- add mic 
- customize svg colors
- add stream labs overlay stuff

### Checking the source files 

### Adding Cam
- Go to the `MISC` section in the scenes
- Select `SOURCES` 
- Update `CAM` from here
- Update `Background` here
- Update `Cam Overlay` here

### Adding Mic

### Customizing SVG Colors
- find SVG file you wish to customize `background.svg`
- open SVG using text editor 
- find line showing hex color for the image `#FFFFFF`
- use color picker or color pallet to find your colors
- replace hex color on SVG with your color in hex format `#F60B0B`
- save
- reload
you should see the newly updated colors reflected in the scenes

### Adding Streamlabs Overlays 
- login to streamlabs
- get URL for overlays 
- open OBS 
- go to `streamlabs overlays` in the overlays section of the scenes
- double click the `SL-*` source in the list
- paste in the URL for that api
- test
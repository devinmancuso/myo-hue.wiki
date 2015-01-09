Welcome to the myo-hue wiki!

#Plans:

## V1 MHP (minimum hackable product)

### Template 1: Light selection landing page
* 3 light objects - responsive row, use bootstrap
* Wave left and right to alter focused object. Have a custom focus state
* Each object contains globe state png, globe name (need GET call)
* fist gesture selects the globe currently focused and navigates to control page (template 2)
* OnDocument.load going to need to grab names and states of globes. There is an API call to handle new lights for later on (comment this in but dont build for MHP)
* Flex gesture turns all lights on and off

### Template 2: Individual light control page
* line icons to represent major actions
* Flex and hold for 5 seconds - go back navigation
* Flex 1 sec turn light on and off (consistent with on/of on template 1)
* Fist and rotate - control brightness
* wave left and right - select through default colour palletes
* pitch accelerometer - change hue variable
* yaw accelerometer - unused or now, might be another secondary colour control variable
* need on/off states for line icons
* need different brightness level png line icons
* need something to represent current colour

## V2

* take what we know and create a single dashboard page where actions for the globe are performed on whichever globe currently has focus. 

## Documents needed
* https://www.npmjs.com/package/myo
* https://github.com/stolksdorf/myo.js/tree/master/experimental
* http://www.developers.meethue.com/documentation/lights-api#11_get_all_lights
* https://developer.thalmic.com/forums/topic/41/?page=1#post-275
* https://github.com/bjohnso5/hue-hacking
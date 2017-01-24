##How to use image tags for running different versions of container side by side
Container images in additional to having names also support "tag" properties which allows you to use those for versioning during both Dev and Production rollout.<BR>
Tags can be added during image creation or later with `Add-ContainerImageTag` cmdlet.<BR>
Sample application in `artisticcheese\iis` image has a bug in it which is showing PI number with series of digits with no "." in it as you can see at the end of last post.

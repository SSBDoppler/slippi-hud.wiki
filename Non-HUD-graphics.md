## New Graphics Outputs

With the coming of OBS control being built into slippiHUD I have made 2 new Overlay outputs called Wait and Handwarmers. They're currently super basic, I plan to make them nicer in the future.

## Handwarmer
![](https://i.imgur.com/7mOuhaw.png)

This page is meant to use your Tournament scene as a source in the lower field, and commentator cams in the upper left box.

## Wait
![](https://i.imgur.com/noJtVhH.png)

This scene is meant to include an AV capture card in the lower right to show off Character Select and Stage Select between matches. While having wide shots of both commentators and players.

## Templates
How these interact with the templates function of SlippiHUD is they got their own folders for their templates. ``` \slippi-hud\graphics\elements\wait ``` for the wait.html and ```\slippi-hud\graphics\elements\handwarmer``` for handwarmer.html 

I only included a slippi-hud-template.js in each folder. If you want it work with other templates, just copy and rename them in there respective folders to match whatever template you're using for slippi-hud. Current options for mix and matching mean renaming everything to the same name.
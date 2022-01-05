## Installing SlippiHUD
To get started you should probably head over and [install node](https://nodejs.org)
[[https://github.com/SSBDoppler/slippi-hud/blob/master/tut/node.png]]

Click that button and run the nodejs installer.

Next you'll want to install nodecg. I reccomend using command line for this part. Its the easiest option.

First press the windows button on your keyboard, then type cmd

You should see something like this

[[https://github.com/SSBDoppler/slippi-hud/blob/master/tut/cmd.png]]

What I and the nodecg website recommend is using nodecg cli for the rest of the install, it's quick and basically painless.

First you'll type into the CMD
`npm install --global nodecg-cli`
Setting the global tag saves so much hassel.

Next you'll navigate to the folder you want to install nodecg in. I reccomend d: drive.

so you'll type
`d:`

Followed by a

`mkdir nodecg`

this will make the folder you install nodecg into

Next
`cd nodecg`
CMD is now in nodecg (I used nodecj because I already have nodecg and you can't make a folder that already exists with mkdir)
[[https://github.com/SSBDoppler/slippi-hud/blob/master/tut/cmd2.png]]

you'll now want to 
`nodecg setup`

followed by
`nodecg install SSBDoppler/slippi-hud`

[[https://github.com/SSBDoppler/slippi-hud/blob/master/tut/cmd3.png]]

Now the node package is installed!

Lastly you'll now need to create a `cfg` folder in the base `nodecg` directory

`nodecg/cfg`

create a file named `slippi-hud.json` in the cfg folder

and enter
`{
	"hudTemplatePath": "elements/templates"
}`

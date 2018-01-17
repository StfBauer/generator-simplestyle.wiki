# Create first SimpleStyle Project

To create a new project open your terminal of choice (PowerShell, cmd, bash, zsh) and exectute:

```yo simplestyle```

This will launch the wizard that creates the base structure and setup of your project.

![First SimpleStyle Project](./assets/01-first-project-wizard.png)

The first option is used to give the project a name. This name will be automatically injected in the ```index.html```.
The second option allows to choose how to organise the patterns. If yes will be selected the following folder will be created in the folder `app/_patterns`.
* atoms
* molecules
* organism
* templates
* pages

After selecting these options some files will be copied to the target directory and `npm install & bower install` will be executed. Once this process have been finished you are ready to create your first style guide.

Now everything is set to create the [[first patterns|Working with patterns]].
In _**sleepingSettings.yml**_

`minecraftCommand: run.bat`

And in **_run.bat_**, remove the pause at the end and add nogui

`java @user_jvm_args.txt @libraries/net/minecraftforge/forge/1.19.3-44.1.0/win_args.txt nogui %*`
> I'm not sure where to put this, but I wanted to share this tidbit of info.

> I was having an issue where I would see all these hanging `/bin/bash` processes calling runner and rake that were being fired off by cron. Turns out my `.rvmrc` file in my app folder was causing the problem. Rvm by default will prompt to trust or not trust the file. This causes bash to hang. The solution I used was to disable the prompt by adding this line to my user rvm file in `~/.rvmrc`

> `rvm_trust_rvmrcs_flag=1`

> This tells rvm to trust all rvmrc files. This is documented here:
> http://wayneeseguin.beginrescueend.com/2010/08/22/ruby-environment-version-manager-rvm-1-0-0/

[[https://github.com/javan/whenever/issues#issue/110]]

The reason that the processes are hanging is because whenever generates crontab entries that first cd into the **release path**.  So /u/apps/my_app/releases/201302121406 instead of /u/apps/my_app/current.  By cd'ing into the release path RVM believes the .rvmrc file is unknown (even though we both know it really isn't).  And since it's unknown, RVM is going to prompt you to trust it.  At which point it hangs.
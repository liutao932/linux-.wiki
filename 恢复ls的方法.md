[hantsy@localhost ~]$ which ls  
alias ls='ls --color=auto'  
    /bin/ls  
[hantsy@localhost ~]$ yum provides /bin/ls  
Loaded plugins: allowdowngrade, fastestmirror, presto, priorities, refresh-  
              : packagekit  
Setting up and reading Presto delta metadata  
No Presto metadata available for google  
No Presto metadata available for skype  
No Presto metadata available for rpmfusion-nonfree-updates  
No Presto metadata available for fedora  
No Presto metadata available for rpmfusion-free-updates  
No Presto metadata available for rpmfusion-free  
No Presto metadata available for adobe-linux-i386  
No Presto metadata available for freshrpms  
No Presto metadata available for rpmfusion-nonfree  
No Presto metadata available for fusion  
coreutils-6.12-17.fc10.i386 : The GNU core utilities: a set of tools commonly  
                            : used in shell scripts  
Repo        : fedora  
Matched from:  
Filename    : /bin/ls  
  
  
  
coreutils-6.12-20.fc10.i386 : The GNU core utilities: a set of tools commonly  
                            : used in shell scripts  
Repo        : updates  
Matched from:  
Filename    : /bin/ls  
  
  
  
coreutils-6.12-20.fc10.i386 : The GNU core utilities: a set of tools commonly  
                            : used in shell scripts  
Repo        : installed  
Matched from:  
Other       : Provides-match: /bin/ls  
  
[hantsy@localhost ~]$ sudo yum reinstall coreutils  
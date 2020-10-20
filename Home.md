# Repokeeper Introduction and Manual

Repokeeper is python script for Arch Linux that helps you to maintain you local repository, or more specifically to build latest AUR packages as listed in your config file, place them into repository folder and recreate repository index.

### Let start with sample config file

```
#list your packages (one per line) below
[packages]
repokeeper


[options]

#permanent storage of generated packages [Edit and uncomment below]*
#repodir=/var/localrepo

#temporary space where packages are to be built [Edit and uncomment below]*
#builddir=/var/buildspace

#the repository name as set in /etc/pacman.conf, it is fine to keep it as is
reponame=local-rk
```

To start with repokeeper you need to do:

* enable and define repodir and builddir. 
* fill in aur packages in "packages" section

Note - above directories have to be writeable by a user who will be running repokeeper - must not be a root. When installing the packages, you will run pacman -S as usual - with root, but for building a root credentials are not needed.

### Command line use

Just run repokeeper, currently only -v switch is available.

### Configuring the repo in pacman.conf

To have the repo recognized and used by pacman, you need to have following entry:

```
[local-rk]
SigLevel = Never
Server = file:///var/repodir/
```
Where the listed directory mush much the one in repokeepr.conf

### Handling of outdated packages and packages (no longer) listed in pacman.conf

Repokeeper do not delete them, but will notify and list such files so that you can do it manually. If this feature will be required I will add command lines switch or config file option. Let me know
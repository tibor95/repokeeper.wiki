# Repokeeper Introduction and Manual

Repokeeper is python script for Arch Linux that helps you to maintain you local repository, or more specifically to build latest AUR packages as listed in your config file, place them into repository folder and recreate repository index.

<br>

### Config file

The config file, by now hardcoded as /etc/repokeeper.conf expects two sections: packages and options:

```
#list your packages (one per line) below
[packages]
repokeeper
package2
package3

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

Note - above directories have to be writeable by a user who will be running repokeeper - must not be a root. When installing the packages, you will run pacman -S as usual - as root, but for building a root credentials are not needed.

<br>

### Command line use

You do not need to use command line flags, but still, following ones are available

```
  -h, --help     show this help message and exit
  -v, --version
  -n, --nodeps   Disable checking and building dependencies from AUR
  --dryrun       Do not build nor recreate repo index
  -l, --list     Print content of repo and exit
```


<br>

### Configuring (adding) the repo in pacman.conf

To have the repo recognized and used by pacman, you need to have following entry:

```
[local-rk]
SigLevel = Never
Server = file:///var/repodir/
```
Where the listed directory must match the one in /etc/repokeeper.conf

<br>

### Handling of outdated packages and packages not/no longer listed in pacman.conf

Repokeeper do delete old versions of packages but will notify and list such files so that you can do it manually.

### Handling of dependencies

Repokeeper by default recognize dependencies and if they are from AUR (most of them are not of course) he tries to build them.
Just note, it does not install anything, so you might install built packages manually after each run or repokeeper and re-run it.

### Listing current content of local repo
```
repokeeper -l
* Parsing configuration file...

Content of repository:
  aften                   0.0.8.3       newest ver. in repo
  celt                    0.11.3.5      newest ver. in repo
  dcaenc                  3.1           newest ver. in repo
  repokeeper              0.3.6.1       
  repokeeper              0.3.7.1       
  repokeeper              0.3.8.1       newest ver. in repo
```


<br>

### Example of CLI output

```
$ repokeeper 
* Parsing configuration file...
 [REPOKEEPER v. 0.3.2]
* Repository location: /var/repokeeper/repodir
* Build/temp. directory: /var/repokeeper/builddir
* Checking AUR for latest versions...
 
 repokeeper             + updating 0.3.1.1 -> 0.3.2-1
 epson-inkjet-printer-escpr - 1.7.8-1 In latest version, no need to update
 viber                  - 13.3.1.22-1 In latest version, no need to update
 gqview                 - 2.0.4-6 In latest version, no need to update
 clamav-unofficial-sigs - 7.0.1-1 In latest version, no need to update
 
* Building packages...

  * * BUILDING: repokeeper (1/1) - 20:20:58
[..... skipping the content...]
* To use the repo you need following two lines in /etc/pacman.conf
    [local-rk]                          # repository will be named 'local-rk'
    Server = file:///var/repokeeper/repodir
 Check log file /tmp/repokeeper.log for list of all packages and versions in repo

* Following 2 packages had not been built:
   wxwidgets-common-light HTTP Error 404: Not found [http://aur.archlinux.org/cgit/aur.git/snapshot/wxwidgets-common-light.tar.gz]
   amule-daemon           makepkg RC: 8

```
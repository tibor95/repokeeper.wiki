# Repokeeper Introduction and Manual

Repokeeper is python script for Arch Linux that helps you to maintain you local repository, or more specifically to build latest AUR packages as listed in your config file, place them into repository folder and recreate repository index.

<br>

### Let start with sample config file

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

Just run repokeeper, currently only -v switch is available.

<br>

### Configuring the repo in pacman.conf

To have the repo recognized and used by pacman, you need to have following entry:

```
[local-rk]
SigLevel = Never
Server = file:///var/repodir/
```
Where the listed directory must match the one in /etc/repokeeper.conf

<br>

### Handling of outdated packages and packages (no longer) listed in pacman.conf

Repokeeper do not delete them, but will notify and list such files so that you can do it manually. If this feature will be required I will add command lines switch or config file option. Let me know

<br>

### Example of CLI output

```
$ repokeeper 
* Parsing configuration file...
 [REPOKEEPER v. 0.3.2]
* Repository location: /var/repokeeper/repodir
* Build/temp. directory: /var/repokeeper/builddir
* Newest versions of packages in your local repository:
 repokeeper-0.3.1.1 epson-inkjet-printer-escpr-1.7.8.1 viber-13.3.1.22.1 gqview-2.0.4.6 clamav-unofficial-sigs-7.0.1.1
* View the log file /tmp/repokeeper.log for a list of outdated packages [1] or packages not listed in your conf file [0].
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
 Also note that all pkg packages present in repodir was put into repo db file, not only those in your config file.
* Newest versions of packages in your local repository:
 repokeeper-0.3.2.1 epson-inkjet-printer-escpr-1.7.8.1 viber-13.3.1.22.1 gqview-2.0.4.6 clamav-unofficial-sigs-7.0.1.1
* View the log file /tmp/repokeeper.log for a list of outdated packages [2] or packages not listed in your conf file [0].
```
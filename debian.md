# Debian

![Last Updated](https://img.shields.io/github/last-commit/HariSekhon/Knowledge-Base?path=debian.md&label=Last%20Updated&color=green)

<https://www.debian.org/>

The legendary, mature widely used stable Linux distribution with the best most reliable tenure.

<!-- INDEX_START -->

- [Key Points](#key-points)
- [Package Management](#package-management)
  - [`apt-get` vs `apt` vs `aptitude`](#apt-get-vs-apt-vs-aptitude)
  - [Get the latest package lists](#get-the-latest-package-lists)
  - [Package Search](#package-search)
  - [Install](#install)
  - [Upgrade](#upgrade)
    - [List Upgradable Packages](#list-upgradable-packages)
    - [Check If A Specific Package is Upgradable](#check-if-a-specific-package-is-upgradable)
    - [Upgrade Only If Installed](#upgrade-only-if-installed)
  - [Which package would provide a given file - `apt-file`](#which-package-would-provide-a-given-file---apt-file)
  - [Local Package Information - `dpkg`](#local-package-information---dpkg)
  - [Sync and manage local deb repositories](#sync-and-manage-local-deb-repositories)
- [Docker](#docker)
  - [Test Upgrades in Docker](#test-upgrades-in-docker)
- [Debian Preseeding - Automated Installations](#debian-preseeding---automated-installations)
  - [Preseed Template](#preseed-template)
  - [HashiCorp Packer + Preseed Config](#hashicorp-packer--preseed-config)
- [Debian Change Log tool](#debian-change-log-tool)
- [Meme](#meme)
  - [Standardizing on Distro](#standardizing-on-distro)

<!-- INDEX_END -->

## Key Points

Philosophical thoroughbred open-source has stood the test of time. It's the open source purist's choice.

Debian has won the Linux distro wars along with its derivative [Ubuntu](ubuntu.md)
due to [Redhat](redhat.md) killing its original open source Redhat and later community effort derivative CentOS in order
to try to force people to pay for Redhat Enterprise Linux. In reality, all this has done is cause Redhat to become a
legacy Linux distribution.

If you could save only one Linux distribution to remain in existence, or bet the future on, it would be Debian.

## Package Management

Debian packages are [deb](https://en.wikipedia.org/wiki/Deb_(file_format)) format files.

`dpkg` installs / uninstalls a single deb package.
It tracks the installed packages in the `/var/lib/dpkg/` directory and can query the list of installed packages
or specific details on a single installed package.

`apt*` programs search and download deb packages from online repositories (or local media) and get `dkg` to install them.

### `apt-get` vs `apt` vs `aptitude`

- `apt-get` - the original package management program
  - `apt-cache` searches the package lists downloaded by `apt-get`

- `apt` - newer wrapper command to `apt-get` with a subset of the functionality but different output format

- `aptitude` - newest with different output again but unlike `apt-get` and `apt` needs to be installed. Not sure why anybody cares to use this longer command, it's not like we get paid by the keystroke...

All three work in a similar way, so where you see `apt-get` you can substitute for `apt` or `aptitude` if you want to see a different output format.

If in doubt, just stick to `apt-get` and `apt-cache` for everything for simplicity.

### Get the latest package lists

Any one of these commands:

```shell
apt-get update
```

```shell
apt update
```

```shell
aptitude update
```

Quiet:

```shell
apt-get update -qq
```

### Package Search

Any one of these commands:

```shell
apt-cache search "$term"
```

`apt` gives a fancier colourised multi-line output for each package found, but I prefer the simpler concise single line format of `apt-get` which is easier to `grep`:

```shell
apt search "$term"
```

`aptitude` uses a different but single line format:

```shell
aptitude search "$term"
```

### Install

```shell
apt-get install "$package"
```

```shell
apt install "$package"
```

```shell
aptitude install "$package"
```

Auto-accept installing without confirmation prompt:

```shell
apt-get install -y "$package"
```

Add `-q` or `-qq` for quiet modes:

```shell
apt-get install -q "$package"
```

Quiet and doesn't prompt:

```shell
apt-get install -qq "$package"
```

Show version that would be installed:

```shell
apt list "$package"
```

Show details on a package without it having to be installed first like with `dpkg`:

```shell
apt show "$package"
```

```shell
apt-cache showpkg "$package"
```

```shell
aptitude show "$package"
```

Show version, repo and debian pinning priority:

```shell
apt-cache policy "$package"
```

Show version and repo in one line concise format without repo pinning priority:

```shell
apt-cache madison "$package"
```

### Upgrade

```shell
apt-get upgrade "$package"
```

```shell
apt upgrade "$package"
```

#### List Upgradable Packages

```shell
apt list --upgradable
```

#### Check If A Specific Package is Upgradable

```shell
apt list --upgradable "$package"
```

This will print almost nothing if the package is already up to date, just this:

```text
Listing... Done
```

But if the package is upgradeable, will output something like this:

```shell
apt list --upgradable tzdata
```

```text
Listing... Done
tzdata/oldstable 2025b-0+deb12u2 all [upgradable from: 2025b-0+deb11u2]
N: There are 2 additional versions. Please use the '-a' switch to see them.
```

With a zero exit code either way.

#### Upgrade Only If Installed

```shell
apt install --only-upgrade "$package"
```

### Which package would provide a given file - `apt-file`

`apt-file` is an optional program, so you have to install it first:

```shell
apt-get install -y apt-file
```

Then download the package list information it needs to search package contents and not just name / version / description:

```shell
apt-file update
```

Now use it to search for which package would provide file `mysql_config`:

```shell
apt-file search mysql_config
```

List a package's contents without having to install it first:

```shell
apt-file list "$package"
```

### Local Package Information - `dpkg`

List installed packages:

```shell
dpkg -l
```

List contents of installed package:

```shell
dpkg -L "$package"
```

Which installed package owns `/usr/bin/mysql_config`:

```shell
dpkg -S /usr/bin/mysql_config
```

What depends on a package:

```shell
apt-cache rdepends --installed "$package"
```

Print package info:

```shell
dpkg -p "$package"
```

```shell
dpkg -s "$package"
```

Check for broken package(s)

```shell
dpkg -C ["$package"]
```

```shell
debconf-get-selections --installer
```

### Sync and manage local deb repositories

```shell
reprepro
```

## Docker

Debian is an excellent choice for a base docker image from which to derive and is used by many docker images in the world,
including several of my own at [HariSekhon/Dockerfiles](https://github.com/HariSekhon/Dockerfiles).

While not as lean as [Alpine](alpine.md), it is full-featured and more compatible.

[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Dockerfiles&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Dockerfiles)

### Test Upgrades in Docker

```shell
docker run -it --rm debian:11 bash
```

Switch to a newer repo:

```shell
sed -i 's/bullseye/bookworm/g' /etc/apt/sources.list
apt update
```

Now see which packages can be upgraded:

```shell
apt list --upgradable
```

```text
Listing...
adduser/oldstable 3.134 all [upgradable from: 3.118+deb11u1]
apt/oldstable 2.6.1 amd64 [upgradable from: 2.2.4]
base-files/oldstable 12.4+deb12u13 amd64 [upgradable from: 11.1+deb11u11]
base-passwd/oldstable 3.6.1 amd64 [upgradable from: 3.5.51]
bash/oldstable 5.2.15-2+b10 amd64 [upgradable from: 5.1-2+deb11u1]
bsdutils/oldstable 1:2.38.1-5+deb12u3 amd64 [upgradable from: 1:2.36.1-8+deb11u2]
coreutils/oldstable 9.1-1 amd64 [upgradable from: 8.32-4+b1]
dash/oldstable 0.5.12-2 amd64 [upgradable from: 0.5.11+git20200708+dd9ef66-5]
debconf/oldstable 1.5.82 all [upgradable from: 1.5.77]
debian-archive-keyring/oldstable 2023.3+deb12u2 all [upgradable from: 2021.1.1+deb11u1]
debianutils/oldstable 5.7-0.5~deb12u1 amd64 [upgradable from: 4.11.2]
diffutils/oldstable 1:3.8-4 amd64 [upgradable from: 1:3.7-5]
dpkg/oldstable 1.21.22 amd64 [upgradable from: 1.20.13]
e2fsprogs/oldstable 1.47.0-2+b2 amd64 [upgradable from: 1.46.2-2+deb11u1]
findutils/oldstable 4.9.0-4 amd64 [upgradable from: 4.8.0-1]
gpgv/oldstable 2.2.40-1.1+deb12u2 amd64 [upgradable from: 2.2.27-2+deb11u2]
grep/oldstable 3.8-5 amd64 [upgradable from: 3.6-1+deb11u1]
gzip/oldstable 1.12-1 amd64 [upgradable from: 1.10-4+deb11u1]
hostname/oldstable 3.23+nmu1 amd64 [upgradable from: 3.23]
...
```

Now test whatever upgrades you want using the usual upgrade commands given above under [Upgrade](#upgrade).

## Debian Preseeding - Automated Installations

Debian can be installed using Preseeding for fully automated hands-off installations:

<https://wiki.debian.org/DebianInstaller/Preseed>

Boot command to start installer with a `preseed.cfg` text config file which can be bundled into an installation medium
such as a DVD iso or served by a web server on the local network.

This is called by adding the following kernel arguments in the installation grub bootloader:

```shell
auto=true url=http://192.168.1.2:8080/preseed.cfg hostname=debian domain=local
```

If you just want to start a quick webserver from your local directory, you can do this which starts a local webserver
on port 8080:

**warning** this will share out your entire `$PWD` local directory contents without authentication so copy to an empty
/tmp directory and share that so nothing else is exposed:

```shell
mkdir -p -v /tmp/serve-preseed &&
cp -v preseed.cfg /tmp/serve-preseed/ &&
cd /tmp/serve-preseed &&

python -m SimpleHTTPServer
```

### Preseed Template

[HariSekhon/Templates - preseed.cfg](https://github.com/HariSekhon/Templates/blob/master/preseed.cfg)

[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Templates&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Templates)

### HashiCorp Packer + Preseed Config

Packer builds fully automated Virtual Machine golden templates from which to clone virtual machines by booting
the Debian installer medium with Debian Preseed template.

Real-world Preseed config used by Packer build:

[HariSekhon/Packer-templates - installers/preseed.cfg](https://github.com/HariSekhon/Packer-templates/blob/master/installers/preseed.cfg)

[HariSekhon/Packer-templates - debian-x86_64.vbox.pkr.hcl](https://github.com/HariSekhon/Packer-templates/blob/master/debian-x86_64.vbox.pkr.hcl)

[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=HariSekhon&repo=Packer&theme=ambient_gradient&description_lines_count=3)](https://github.com/HariSekhon/Packer)

## Debian Change Log tool

```shell
debchange
```

```shell
dch
```

`--increment` adds a new entry and drops you in to editor, with a username + timestamp footer eg:

```shell
dch -i -c hadoop.log
```

## Meme

### Standardizing on Distro

![Standardizing on Distro](images/orly_standardizing_on_debian_ubuntu_not_all_linux_distros_cool_any_more.png)

**Ported from private Knowledge Base page 2010+ - not sure why so late given usage from 2002 - young guys don't know the value of documentation**

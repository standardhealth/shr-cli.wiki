## Table of Contents
**[1. Background](#background)**

**[2. Windows Installation Instructions](#windows-installation-instructions)**
* [2.1 Supporting Software](#supporting-software)
* [2.2 SHR-CLI Tool](#shr-cli-tool)
* [2.3 FHIR IG Generation Tool](#fhir-ig-generation-tool)

**[3. macOS Installation Instructions](#macos-installation-instructions)**
* [3.1 Supporting Software](#supporting-software-1)
* [3.2 SHR-CLI Tool](#shr-cli-tool-1)
* [3.3 FHIR IG Generation Tool](#fhir-ig-generation-tool-1)

# Background
CIMPL (and, by extension, the `shr-cli` tool) is a text-based tool that requires its users to understand and use your operating system's [command line](https://en.wikipedia.org/wiki/Command-line_interface).

* TODO: Administrator access warning!
* TODO: Proxy warnings!
* TODO: Basic instructions about working with the command line?
  * https://www.youtube.com/watch?v=oQc-2gsjgDg
* TODO: Basic training for git?
  * https://gist.github.com/jaseemabid/1321592
  * https://try.github.io/

# Windows Installation Instructions

## Supporting Software
Unlike most applications that include a standalone installation file that you can click on to install, CIMPL is dependent on the installation of other applications, like [Node.js](#node-js-for-windows), [Yarn](#yarn-for-windows), [Git](#git-for-windows), and [Visual Studio Code](#visual-studio-code).

### Node.js for Windows
The CIMPL command-line utilities are built using the [Node.js runtime environment](https://nodejs.org/).  It is recommended that CIMPL developers [download and install the LTS (long-term support) version of Node.js](https://nodejs.org/).  Use the default options in the installer file (i.e., just keep clicking 'Next' until the installation is complete)

### Yarn for Windows
[Yarn](https://yarnpkg.com/lang/en/) is a dependency manager that ensures that all the prerequisite code libraries on which for CIMPL depends are properly installed.  It is recommended that CIMPL developers [download and install the stable version of Yarn](https://yarnpkg.com/en/docs/install#windows-stable).  Use the default options in the installer file (i.e., just keep clicking 'Next' until the installation is complete)

### Git for Windows
Git is a free and open source distributed version control system that allows developers working simultaneously on a single project to manage various updates to their code.

Git is not a strict dependency (i.e., you can run the `shr-cli` tool without git), but it is recommended for CIMPL model developers to use git, along with a hosted git solution like [GitHub](https://github.com/) or [GitLab](https://gitlab.com/explore).

Download the [installation package for Git for Windows](https://git-scm.com/download/win) and run it, using the default options in the installer file (i.e., just keep clicking 'Next' until the installation is complete).

This will install a few applications, but the most useful for CIMPL development will be the 'Git Bash' application.  This opens a command-line prompt which emulates the use of git on a Unix-based system (e.g., Linux or macOS).  Most CIMPL developers use Unix-based systems, so you may want to use 'Git Bash' for working with CIMPL instead of the standard Windows command line.  There are many tutorials online about the use of git.  Users that are new to Unix or bash may find this [video introduction to Git Bash](https://www.youtube.com/watch?v=oQc-2gsjgDg) helpful.

### Visual Studio Code
[Visual Studio Code](https://code.visualstudio.com/) (occasionally referred to as 'VSCode', or simply 'Code') is not a strict dependency (i.e., you can author CIMPL files using any text editor), but it is recommended that you use it for CIMPL development.  An extension for VSCode has been developed that offers syntax highlighting, autocomplete, and other things that make life easier.

To get started, download and install the latest stable build from the [VSCode homepage](https://code.visualstudio.com).  You can use the default options in the installer file, but some developers find it helpful to check these checkboxes during the installation wizard:
* Add "Open with Code" action to Windows Explorer file context menu
* Add "Open with Code" action to Windows Explorer directory context menu
* Register Code as an editor for supported file types

#### Proxy Setup 
_Note: If your organization **does not** use a proxy server (this is fairly common in workplaces), you can skip ahead to the [CIMPL Extension Setup](#cimpl-extension-setup)._

To ensure that Visual Studio Code can download extensions, a couple lines of code need to be added to the user settings file.  Code's user settings are a bit different than you may be used to - they are all stored in a JSON file that can be edited from within VS Code (for more information, check out the [user settings documentation](https://code.visualstudio.com/docs/getstarted/settings)). To add the proxy settings:
* Open Visual Studio Code
* Open the User Settings menu (File -> Preferences -> Settings in the menu bar or `Ctrl + ,`)
* Copy the following lines between the curly brackets in the panel on the right side (replacing `http://your.proxy.org` with your actual proxy server)
  * `"http.proxy": "http://your.proxy.org",`
  * `"http.proxyStrictSSL": false`
* Your User Settings should look like this:

![Windows User Settings](https://github.com/standardhealth/cimpl-tutorial/blob/master/images/windows_proxy_settings.png?raw=true)
* Save the changes (Using File -> Save in the menu bar or `Ctrl + S`)
* Exit and re-open Visual Studio Code to make sure the settings take effect

#### CIMPL Extension Setup
CIMPL authors have created tools for VSCode that offer syntax highlighting, autocomplete, and other things that make life easier. These tools are known as 'extensions' in VS Code (for more information, watch this [video about working with extensions](https://code.visualstudio.com/docs/introvideos/extend)).  To enable CIMPL syntax highlighting in VS Code:
* Open the extensions menu (Using View -> Extensions in the menu bar, `Ctrl + Shift + X`, or the icon on the bottom of the left toolbar that looks like a box inside of a box)
* By default, the extensions are filtered by `@sort:installs`. Replace this with `cimpl`
* Look for the `vscode-language-cimpl` extension and click the `Install` button, then the `Reload` button

## SHR-CLI Tool
With the supporting software installed, you can move on to installing the actual `shr-cli` tool.  Open 'Git Bash' and enter the following commands:
```
cd ~
mkdir cimpl
cd cimpl
git clone https://github.com/standardhealth/shr-cli.git
```
This grabs the latest version of the `shr-cli` tool and places it in the `~/cimpl/shr-cli` directory.

## FHIR IG Generation Tool
TODO: Break this out

In order to run the IG publisher, you must first install [Java](https://www.java.com/en/download/help/download_options.xml) and Jekyll (Windows: [Part 1](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/) / [Part 2](http://jekyll-windows.juthilo.com/2-jekyll-gem/), [Mac/Linux](https://jekyllrb.com/docs/installation/)). You may need to [set up a proxy if you are behind a firewall](https://github.com/standardhealth/shr-cli#creating-the-fhir-implementation-guide-using-an-http-proxy), since the process tries to access external terminology servers. 

That's it!  To test whether your CIMPL environment has been properly set up, try the [Hello World](https://github.com/standardhealth/shr-cli/wiki/Hello-World) example.

# macOS Installation Instructions

## Supporting Software
Unlike most applications that include a standalone installation file that you can click on to install, CIMPL is dependent on the installation of other applications, like [Node.js](#node-js-for-macos), [Yarn](#yarn-for-macos), [Git](#git-for-macos), and [Visual Studio Code](#visual-studio-code-1).

### Node.js for macOS
The CIMPL command-line utilities are built using the [Node.js runtime environment](https://nodejs.org/).  It is recommended that CIMPL developers [download and install the LTS (long-term support) version of Node.js](https://nodejs.org/).  Use the default options in the installer file (i.e., just keep clicking 'Next' until the installation is complete)

### Yarn for macOS
[Yarn](https://yarnpkg.com/lang/en/) is a dependency manager that ensures that all the prerequisite code libraries on which for CIMPL depends are properly installed.  Ironically enough, installation of yarn on macOS requires the installation of [Homebrew](https://brew.sh/), a package manager for macOS.

To install homebrew, enter the following in a terminal window:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Once homebrew is installed, yarn can be installed by entering the following in a terminal window:
```
brew install yarn
```

### Git for macOS
Git is a free and open source distributed version control system that allows developers working simultaneously on a single project to manage various updates to their code.

Git is not a strict dependency (i.e., you can run the `shr-cli` tool without git), but it is recommended for CIMPL model developers to use git, along with a hosted git solution like [GitHub](https://github.com/) or [GitLab](https://gitlab.com/explore).

With [homebrew](#homebrew) installed, you can simply run the following in your terminal window:

```
brew install git
```

### Visual Studio Code
[Visual Studio Code](https://code.visualstudio.com/) (occasionally referred to as 'VSCode', or simply 'Code') is not a strict dependency (i.e., you can author CIMPL files using any text editor), but it is recommended that you use it for CIMPL development.  An extension for VSCode has been developed that offers syntax highlighting, autocomplete, and other things that make life easier.

To get started, download and install the latest stable build from the [VSCode homepage](https://code.visualstudio.com).

#### Proxy Setup 
_Note: If your organization **does not** use a proxy server (this is fairly common in workplaces), you can skip ahead to the [CIMPL Extension Setup](#cimpl-extension-setup-1)._

To ensure that Visual Studio Code can download extensions, a couple lines of code need to be added to the user settings file.  Code's user settings are a bit different than you may be used to - they are all stored in a JSON file that can be edited from within VS Code (for more information, check out the [user settings documentation](https://code.visualstudio.com/docs/getstarted/settings)). To add the proxy settings:
* Open Visual Studio Code
* Open the User Settings menu (Code -> Preferences -> Settings in the menu bar or `Command + ,`)
* Copy the following lines between the curly brackets in the panel on the right side (replacing `http://your.proxy.org` with your actual proxy server)
  * `"http.proxy": "http://your.proxy.org",`
  * `"http.proxyStrictSSL": false`
* Your User Settings should look like this:

![macOS User Settings](https://github.com/standardhealth/cimpl-tutorial/blob/master/images/macos_proxy_settings.png?raw=true)
* Save the changes (Using File -> Save in the menu bar or `Command + S`)
* Exit and re-open Visual Studio Code to make sure the settings take effect

#### CIMPL Extension Setup
CIMPL authors have created tools for VSCode that offer syntax highlighting, autocomplete, and other things that make life easier. These tools are known as 'extensions' in VS Code (for more information, watch this [video about working with extensions](https://code.visualstudio.com/docs/introvideos/extend)).  To enable CIMPL syntax highlighting in VS Code:
* Open the extensions menu (Using View -> Extensions in the menu bar, `Command + Shift + X`, or the icon on the bottom of the left toolbar that looks like a box inside of a box)
* By default, the extensions are filtered by `@sort:installs`. Replace this with `cimpl`
* Look for the `vscode-language-cimpl` extension and click the `Install` button, then the `Reload` button


## SHR-CLI Tool
With the supporting software installed, you can move on to installing the actual `shr-cli` tool.  Open a terminal window and enter the following commands:
```
cd ~
mkdir cimpl
cd cimpl
git clone https://github.com/standardhealth/shr-cli.git
```
This grabs the latest version of the `shr-cli` tool and places it in the `~/cimpl/shr-cli` directory.

## FHIR IG Generation Tool
TODO: Break this out

In order to run the IG publisher, you must first install [Java](https://www.java.com/en/download/help/download_options.xml) and Jekyll (Windows: [Part 1](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/) / [Part 2](http://jekyll-windows.juthilo.com/2-jekyll-gem/), [Mac/Linux](https://jekyllrb.com/docs/installation/)). You may need to [set up a proxy if you are behind a firewall](https://github.com/standardhealth/shr-cli#creating-the-fhir-implementation-guide-using-an-http-proxy), since the process tries to access external terminology servers. 

That's it!  To test whether your CIMPL environment has been properly set up, try the [Hello World](https://github.com/standardhealth/shr-cli/wiki/Hello-World) example.
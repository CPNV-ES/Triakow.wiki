# Installation

We support **windows** installation only.

## IDE

Our team chose to work with  **IntelliJ IDEA** because it's a fully fledged IDE that contains most tools we will ever need by default and it's pretty easy to install the few missing. It has one of the best support for code completion and support pretty much any language. Also as it's the usual editor for most team members and we can keep being productive.

Compared to its main competitor, Visual Studio Code, which is open source and could save us money we find that as most tools are developed by the same company they are more consistent with one another in their design and some plugins have a better support behind them.

### IDE version
2019.3.3

### Settings 

* **Tabs:** 2 paces
* **File encoding:** UTF-8
* **Line separator:** CRLF
* **JavaScript language version:** React JSX

### Plugins
 
* **Default IDE plugins** (JS, CSS, HTML, GIT, NodeJs)
* **[Grazie ~201.5616.10](https://plugins.jetbrains.com/plugin/12175-grazie)**: for spelling check
* **[Key Promoter X ~2020.1.1](https://plugins.jetbrains.com/plugin/9792-key-promoter-x):** to increase team productivity 
* **[Nyan Progress Bar ~1.14](https://plugins.jetbrains.com/plugin/8575-nyan-progress-bar):** to have a good day

## Environment

### Requirement 

* Choco [Package manager]
* Cmder [Console emulator for windows]
* git
* node 12.16.0
* npm 6.13.4

### Requirement installation

* [Install choco by following this](https://chocolatey.org/install)
* Then open a CMD as admin
* `choco install cmder git nodejs-lts`

### Project installation

1. clone project
1. `cd Triakow` 
1. `git checkout develop` 
1. `npm install`
1. `npm start`


If everything run well you should be able to go to http://localhost:3000
and see the project running

### Project import in IDE

Just follow the normal File > Project > Project from existing source > select the path > 
and let the IDE take car of the rest 
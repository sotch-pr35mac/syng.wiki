Welcome to Syng, here is a quick tutorial for helping you get started developing Syng. Before submitting a pull request for any new feature, please review the [contribution guidelines](https://github.com/sotch-pr35mac/syng/blob/master/CONTRIBUTING.md) and the [code of conduct](https://github.com/sotch-pr35mac/syng/blob/master/CODE_OF_CONDUCT.md). 

## Understanding the development structure
#### Branches

__Notice: This information is out of date.__

The first step is understanding the Syng repository development structure. Syng uses a three-branch development structure and `gh-pages`. The `gh-pages` branch is just the code for the [Syng website](http://syngdict.com). The structure of the three main branches are described in the table below.

<table>
   <thead>
      <tr>
         <th>Branch</th>
         <th>Permanent</th>
         <th>Merges Into</th>
         <th>Branches From</th>
         <th>Description</th>
      </tr>
   <thead>
   <tbody>
      <tr>
         <td><code>master</code></td>
         <td>Yes</td>
         <td>N/A</td>
         <td>N/A</td>
         <td>Reflects the latest stable build.</td>
      </tr>
      <tr>
         <td><code>develop</code></td>
         <td>Yes</td>
         <td><code>staging</code></td>
         <td><code>master</code></td>
         <td>Reflects the latest changes.</td>
      </tr>
      <tr>
         <td><code>staging</code></td>
         <td>No</td>
         <td><code>master<code></td>
         <td><code>develop</code></td>
         <td>Where staging changes take places like updating version number.</td>
      </tr>
      <tr>
         <td><code>feature-*</code></td>
         <td>No</td>
         <td><code>develop</code></td>
         <td><code>develop</code></td>
         <td>Feature branches for community development that are merged into <code>develop</code>.</td>
      </tr>
   </tbody>
</table>

As shown in the table above, branch `master` is always the latest stable build of Syng, and cannot be pushed to directly, only by pull request. Branch `develop` is where development takes places. For disparate features it is also appropriate to use supporting feature branches in the form `feature-mycoolfeature`. Support feature branches should be branched from `develop` and should also get merged into `develop`. Branch `staging` is a temporary branch that only exists when about to make a new stable release. The only changes in `staging` should be changing the environment from development to stable. `staging` is also where a version number to the new stable release will get assigned. 

#### Versioning 
Syng uses [Semantic Versioning (semver)](https://semver.org/), and all notable changes should be recorded in the [Changelog](https://github.com/sotch-pr35mac/syng/blob/master/CHANGELOG.md).

#### Commits
Commit messages should be short and informative, stating what work was done since the latest commit, and the status of that work (ie. Fixed, Working, WIP). Syng is also a [Commitizen](https://github.com/commitizen/cz-cli) friendly repository. Feel free to use commitizen to commit to Syng, however it is not required. 

## Development Stack
Foundationally, Syng is built on [Electron](http://electron.atom.io/), [Vue.js](https://vuejs.org/), and [IView](http://v1.iviewui.com/). Primarily Syng is developed with JavaScript, HTML, and CSS, however, some tasks are being moved over to Rust, like in the [syng-dictionary-creator](https://github.com/sotch-pr35mac/syng-dictionary-creator). 

#### Electron 
Electron is a framework for developing cross platform applications with web technologies. Node.js runtime is used for the back-end, and Chromium for the front-end. This allows Syng to be written once in languages like JavaScript and HTML and then be deployed on Mac, Linux, and Windows systems. 

#### Vue.js
Vue.js is a framework for building user interfaces. Vue.js allows Syng to be built in a modular and recyclable way. Vue.js also allows for declarative rendering and syncing of input values that make it easier to build bigger features more reliably. Be aware when reading Vue.js documentation that Syng currently uses Vue.js version 1. 

#### IView
IView is a Vue.js UI component library for [Ant-Design](https://ant.design/), the design language Syng uses since v1.0.0. Be aware when reading IView documentation that Syng currently uses IView version 1. 

## Setting up the project and repository
The next step is setting up the project and the repository. Go ahead and [fork](https://help.github.com/articles/fork-a-repo/) [the project](https://github.com/sotch-pr35mac/syng). After you have forked Syng, [clone](https://help.github.com/articles/cloning-a-repository/) it to begin work locally. 

The next step after cloning is to create a feature branch for the feature being worked on. Features branches should be branched off of the `develop` branch, and should have a descriptive name. All feature branches should have a name that begins with `feature-` and then the name of the specific feature being worked on. For example, a text-to-speech feature would have a name like `feature-tts`. To create this feature branch follow the steps below:
1. `git checkout develop`
2. `git checkout -b feature-<my new feature>`

When your feature is ready, you can create a [pull request](https://help.github.com/articles/creating-a-pull-request/) from your feature branch to the `develop` branch on this repository. Please make sure to a reasonable degree that your feature works on Mac, Windows, and Linux. Please do not build something that will only work for one system, without having an appropriate plan or alternative to get it to work on the other systems. 

## Starting Syng
In order to start Syng, you have to have [Node](https://nodejs.org/en/) and [yarn](https://yarnpkg.com/en/) installed. Once you have Node and npm installed, you can start Syng by navigating to the directory you cloned Syng into by the following commands:
1. `yarn install`
2. `yarn dev`

To start Syng with developer tools, edit the file `app/src/main.js` to have the line 
```javascript
mainWindow.openDevTools()
``` 
under the line 
```javascript
mainWindow.loadURL("file://"+__dirname+"/../views/index.html");
``` 

## Project structure
The Syng project structure is as follows:

```text
.
├── app
│   ├── src
|   |   ├── db
|   |   └── component
│   ├── style
│   └── views
├── node_modules
└── assets
    └── syng-logo.png
```

#### Important Files
Here are some important files that might be a good jumping off point to developing your new feature:
- `app/src/main.js` This is the main file that gets read first by electron. It defines windows and their behaviour. It also handles logic regarding the filesystem. 
- `app/views/index.html` This is the html file for the main window in Syng. 
- `app/src/app.js` This is the main vue file used by the html file for the main window at `app/views/index.html`. It defines all the major components to be used in Syng (ie. Tools, Search, Bookmarks, Study, etc.)

---
If you have any questions or concerns regarding this article or getting started with development in general, don't hesitate to [open up an issue](https://github.com/sotch-pr35mac/syng/issues).
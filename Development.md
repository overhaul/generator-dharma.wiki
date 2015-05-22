Explain how the default build setup works.

## Code Style
> Coding standards help avoid common coding errors, improve the readability of code, and simplify modification. They ensure that files within the project appear as if they were created by a single person. Following the standards means anyone will be able to understand a section of code and modify it, if needed, without regard to when it was written or by whom.

You may notice some extra files at the root of a new project:
```
.editorconfig
.jscsrc
.jshintrc
phpcs.xml
.scss-lint.yml
```

These files contain configuration settings for different “linters”, programs which check the code in a given file against various syntax rules. Linters can be run from the command-line, but also as part of the build process, or even while editing, through text editor plugins.

Install the different linters with these commands:
```shell
npm install -g jscs jshint
gem install scss_lint
```

_*Installing PHP_CodeSniffer is a bit more complicated, installations steps to follow._

### Editor plugins
#### Atom
* **[editorconfig](https://atom.io/packages/editorconfig)**
* [linter-jscs](https://atom.io/packages/linter-scss-lint)
* [linter-jshint](https://atom.io/packages/linter-jshint)
* [linter-phpcs](https://atom.io/packages/linter-phpcs)
* [linter-scss-lint](https://atom.io/packages/linter-scss-lint)

#### Brackets
* **[brackets-editorconfig](https://github.com/kidwm/brackets-editorconfig)**
* [brackets-jscs](https://github.com/globexdesigns/brackets-jscs)
* [brackets-jshint](https://github.com/cfjedimaster/brackets-jshint)
* [brackets-phpcs](https://github.com/jeffslofish/brackets-PHPCS-client)
* [brackets-scss-lint](https://github.com/chimo/brackets-scss-lint)

#### SublimeText
* **[editorconfig](https://packagecontrol.io/packages/EditorConfig)**
* [sublimelinter-jscs](https://packagecontrol.io/packages/SublimeLinter-jscs)
* [sublimelinter-jshint](https://packagecontrol.io/packages/SublimeLinter-jshint)
* [sublimelinter-phpcs](https://packagecontrol.io/packages/SublimeLinter-phpcs)
* [sublimelinter-scss-lint](https://packagecontrol.io/packages/SublimeLinter-contrib-scss-lint)

The code styles are generally based on [WordPress’ coding standards](https://make.wordpress.org/core/handbook/coding-standards/), with a few opinionated adjustments.


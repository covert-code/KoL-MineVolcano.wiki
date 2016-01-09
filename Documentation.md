###Table of Contents
* [License](https://github.com/AllenTuring/KoL-MineVolcano/wiki/Documentation#license)
* [Standards](https://github.com/AllenTuring/KoL-MineVolcano/wiki/Documentation#standards-and-conventions)
    * [Naming](https://github.com/AllenTuring/KoL-MineVolcano/wiki/Documentation#naming)
    * [Usage](https://github.com/AllenTuring/KoL-MineVolcano/wiki/Documentation#usage)
    * [Internal Documentation](https://github.com/AllenTuring/KoL-MineVolcano/wiki/Documentation#internal-documentation)
    * [Structure](https://github.com/AllenTuring/KoL-MineVolcano/wiki/Documentation#structure)
* [Usage](https://github.com/AllenTuring/KoL-MineVolcano/wiki/Documentation#usage-1)

&nbsp;

# License

This software falls under the [Creative-Commons Attribution Share-Alike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/legalcode) (cc-by-sa). [Share it, edit, use it, credit](http://creativecommons.org/licenses/by-sa/4.0).

# Standards and Conventions

Standards are adapted from [CS61B-style](https://cs61bl.github.io/materials/guides/style-guide.html)

The file **MUST** end with a newline.

#### Naming

Since there is no package schema in ASH scripts, all names of elements of this library should start with the prefix `utils_mining_`. All suffix names follow the programming [lowerCamelCase](https://en.wikipedia.org/wiki/CamelCase) naming convention. Parameter names, function names, and field names must be descriptive. (Please, no cultural references).

#### Usage

This script is usable from the graphical CLI. The command must conform to the form:

    minevolcano [turns]

Parameters:
* `turns` is a non-optional parameter that specifies the number of adventures to spend.

#### Internal Documentation

Major sections should be marked with `/** two-asterisk **/` level comments and minor sections should be marked with `/** three-asterisk ***/` level comments.

All functions and fields should be fully described with `//doubleslash` commentary. If expensive, runtime and space bounds should be provided.

#### Structure

Helper functions should appear before their children. They should have their own utility and be fully documented.

Fields and functions should appear in the file as closely as possible to the order they appear here.

Appropriate indentation with a buffer size of four spaces should be applied. All separate elements should be separated with blank lines.

&nbsp;

## Usage

In the Graphical CLI, run the command `minevolcano X` where `X` is the number of turns you want to spend.

##### Example
The following code spends 153 turns mining [the Gold mine](http://kol.coldfront.net/thekolwiki/index.php/The_Velvet_/_Gold_Mine_%28Mining%29).

    > minevolcano 153

&nbsp;

***

##### Want to contribute to this project?

[Fork](https://help.github.com/articles/fork-a-repo/), add [documented changes](http://docs.writethedocs.org/writing/beginners-guide-to-docs/) on [a new branch](https://help.github.com/articles/creating-and-deleting-branches-within-your-repository/), [test](https://en.wikipedia.org/wiki/Software_testing), [merge](https://help.github.com/enterprise/11.10.340/user/articles/merging-branches/), and [create a pull request](https://help.github.com/articles/creating-a-pull-request/).
Welcome to the "Kill The Werewolf" wiki!

Documenting Process

Feb 23, 2018

Currently I am trying to figure out how to simply start express again. This is sort of a review. Below I will document command line steps and so forth. Notes for certain steps will documented with an asterisk (*). I should probably research how to write readMe markup...

Express

A web framework is a set of tools, libraries or software that reduces the overhead of developing web applications.

Some features that a web framework may provide are: →

templating - to keep logic out of your presentation
routing - for mapping urls to pages/functionality
middleware - a pipeline of functions to manipulate and work with the request and response
database access - an abstraction layer for dealing with databases
general project structure - a standard way for organizing your project

Web frameworks can also be very minimal:

only providing a small amount of core functionality
… and leaving other features to be integrated piecemeal as needed
(these tend to be smaller, and more bare bones)

A Microframework, or a minimal web framework:

has a simple, but extensible set of core functionality
won't make too many design decisions for you (and the ones that are made are usually changeable)
leaves many features up to the developer (and usually relies on third-party tools and libraries for those features)
maybe even fits in a single file!

'npm init'
<br/>&nbsp;&nbsp;* package.json is used for specifying how your code is imported into another file (what name to use, what the license is, etc.).
<br/>&nbsp;&nbsp;* main in package.json specifies the entry point of your app (for module importing)
<br/>&nbsp;&nbsp;* dependencies - tracks required libraries and packages for you actual project to be installed and deployed 'npm install --save'
<br/>&nbsp;&nbsp;* devDependencies - dependencies that are only necessary if you're working on or developing a project 'npm install --save-dev'

'npm install express-generator'




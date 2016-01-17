# Using scss

##contents
* [Installation and configuration](#installation-and-configuration)
* [partials](#partials)
* [including css in other scss files](#including-css-in-other-scss-files)
* [variables](#variables)
* [comments](#comments)

## Installation and Configuration

1. install ruby using windows installer
2. open up a command prompt and enter "gem install compass sass"
3. once installed, cd to the source root directory and enter "compass init"
4. go to your IDE or windows explorer. There should be a new file called "config.rb". if there are any existing .scss files, it may also compile these and add some other files. feel free to delete these
5. open the config.rb file. add a new line containing "syntax=scss" to specify that you want scss rather than sass syntax. enter your scss and css directory paths against the corresponding *_dir parameters
6. by default, when css is compiled, the compiler will comment your css files with the line numbers from the related scss files. if you want to turn this off, uncomment the line_comments parameter (i.e. remove the leading #)
7. return to the command prompt and enter "compass watch [path/to/watchedfile]". this will watch for any changes that have been saved and will automatically (re)build the corresponding css file (when an scss file is saved, return to the command prompt and check output. if you want the output to include timestamps, add --time to the above command). you are now set up and ready to write scss. (note: a sass-cache directory will also be created. this can be added to .gitignore)

[back to top](#using-scss)

##partials

partials are css snippets that can be included in other scss files (see section on imports). all partial file names must begin with an '_'(underscore, e.g. '_variables.scss'). partials are useful for including things like variables (see section on variables)

[back to top](#using-scss)

## including css in other scss files

to do this, write @import "[path to .scss file]". once imported, you will be able to access any variables in partial files or simply just include any other .scss file (a common use case is to have a central .scss file which will only contain import statements to all other .scss files that are not partials). Note that you only have to write the filename of the .scss file. you do not need to include the .scss extension. also, paths to files in other directories are written as normal (e.g. './partials/variables' for a file in a partials folder)

[back to top](#using-scss)

##variables

variables are written in the following syntax: $[variableName]:[assigned-value]; (e.g. $colour:; blue). the variable can then be used as a replacement for a property value (e.g 

h1{

color:$colour;

}

[back to top](#using-scss)

## comments

in your .scss files, single line comments can be used "//like this" without the risk of accidentally commenting out actual style rules like in standard css. when scss is compiled to css, this style of comment will not be included in the css file. multi-line comments (i.e /* comment */) will be though.

[back to top](#using-scss)
Parsing software is available on machines in the lab in Fenwick 406.


## Overview

Once you have built a parser, a typical work cycle looks like this:

1.  Generate a list of words to parse
2.  Parse the list
3.  If you find new vocabulary, edit the Pliny project's lexicon of stems
4.  Rebuild the parser
5.  Return to step 2 until you parse 100% of your target vocabulary

## Set up

### Software and data sets

-  You should already have a clone of this repository ([plinius](https://github.com/HCMID/plinius.git))
-  Clone the [tabulae system](https://github.com/neelsmith/tabulae) for building parsers
-  For reference, you may also want to clone the data set for parsing [paradigms in Allen-Greenough](https://github.com/neelsmith/ag-morph)

### Configuration

In the `tabulae` repository, make a copy of `conf.properties` for your pliny data (e.g., named `pliny.properties`).   The one line you need to edit is the line `datadir = datasets`.  Replace `datasets` with the full path to your pliny repository's morphology directory.  It will look something like `datadir = /FULL/PATH/TO/PLINY/plinius/morphology`.


## Building a parser

In the `tabulae` directory, open an sbt REPL.  From a bash shell: `sbt`.  You can then compile a parser with

    fst plinius CONFIG_FILE

where `CONFIG_FILE` is the name of your pliny configuration file.  E.g., you might run `fst plinius pliny.properties`.

This will build a parser named `latin.a` in the subdirectory `parsers/plinius`.


## Parsing a word list:  current option

Create a file  listing one word per line.   You can use the program `fst-infl` to parse a word list from the bash shell (NOT sbt) in the `tabulae` root directory as follows: 


    fst-infl parsers/plinius/latin.a FILENAME

where `FILENAME` is the name of the file listing words.  (You can omit `FILENAME` if you put the words in a file named `wordslist.txt` in the `tabulae` directory.)

 If `fst-infl` is not on your classpath (ie, if bash can't find it), look at your configuration file:  it should be defined there, and you can use the full path to it, e.g.

    /usr/local/bin/fst-infl parsers/plinius/latin.a FILENAME




### (PLANNED SBT TASK: not currently implemented)

Then from the `sbt` REPL, run:

    parse plinius FILENAME

where `FILENAME` is the name of the file listing words.  (You can omit `FILENAME` if you put the words in a file named `wordslist.txt` in the `tabulae` directory.)

## Editing the Pliny lexicon

In the `plinius` repository, the directory `morphology/stems-tables` is where you edit the lexicon of stems.  It has one subdirectory for each type of analysis (roughly similar to parts of speech).  Files in these directories are tables in plain-text files, with columns separated by `#`.

You may put as many files in these subdirectories as you like.  The only requirement is that the file name end in `.cex` (and please keep things sane by avoiding using white spaces in your file name, as you should generally do if you're creating data to exchange easily across the internet with users of multiple operating systems).  Each of these directories has a `README` file describing the layout of columns for that particular "part of speech".


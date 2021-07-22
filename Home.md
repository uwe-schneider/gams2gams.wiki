Welcome to the gams2gams wiki!

# GAMS to GAMS 

* [Description](https://github.com/uwe-schneider/gams2gams/wiki#description)
* [Installation](https://github.com/uwe-schneider/gams2gams/wiki#installation)
* [Basic Syntax](https://github.com/uwe-schneider/gams2gams/wiki#basic-syntax)
* [Format Options](https://github.com/uwe-schneider/gams2gams/wiki#format-options)
* [Examples](https://github.com/uwe-schneider/gams2gams/wiki#examples)

***

Other GAMS interfaces

| [GAMS2Gnuplot](https://github.com/uwe-schneider/gnuplotxyz/wiki#gnuplotxyzgms) | [GAMS2Shademap](https://github.com/uwe-schneider/gams2shademap/wiki#gams-to-shademap)  | [GAMS2Powerpoint](https://github.com/uwe-schneider/gams2powerpoint/wiki#gams-to-powerpoint)  | [GAMS2GAMS](https://github.com/uwe-schneider/gams2gams/wiki#gams-to-gams)  | [GAMS Memory](https://github.com/uwe-schneider/gamsmemory/wiki#gams-memory-analysis-tool) |
|:-:|---|---|---|---|

***

# Description

GAMS2GAMS is GAMS utility which facilitates writing of GAMS data to an external ascii file. This can be useful to produce a clean input data file after many calculations with original data from different sources.


# Installation 

There are two alternative installation options. The minimum installation is easier and quicker. The installation through a compilation file allows you to change some options. 

## A) Minimum installation (no compilation)

Download [gams2gams.gms](https://raw.githubusercontent.com/uwe-schneider/gams2gams/master/gams2gams.gms) file and place in .\inclib sub-directory of GAMS system directory

## B) Installation with compilation

Download compilation file ([1_compile_gams2gams.gms](https://github.com/uwe-schneider/gams2gams/raw/master/1_compile_gams2gams.gms))

Open 1_compile_gams2gams.gms in editor

Optional: Adjust scope of the interface (SCALAR maxcolcount, SCALAR listingexit, SET dimensions, SET arguments) - If you use higher values, the interface will be slower

Run 1_compile_gams2gams.gms in GAMS (This will install two file in the .\inclib subdirectory)

# Basic Syntax

`$libinclude gams2gams <parameter1> [<parameter2>]`

# Format Options 

The rowdim option defines how many dimensions are put in rows. For example, if the parameters has 5 indexes, a value of 3 would produce a table format with the first three indexes as row dimensions and the next 2 indexes as column dimension. The default value is equal to the number of indexes and produces a list format. If the value is larger than the number of indexes, the list format is used as well. 

`$setglobal gams2gams_rowdim  <#>` 

The following options can be used to adjust the format of fields in the output file: nd = number of decimals shown, nw/lw/tw = numerical/label/text field length, nj/lj/tj = numerical/label/text field justification (1=right, 2=left, 3=center). 

`$setglobal gams2gams_nd <#>`

`$setglobal gams2gams_nw <#>`

`$setglobal gams2gams_lw <#>`

`$setglobal gams2gams_tw <#>`

`$setglobal gams2gams_nj <#>`

`$setglobal gams2gams_lj <#>`

`$setglobal gams2gams_tj <#>`

`$setglobal gams2gams_tf <#>` Note: .tf=4 produces quotes  

The startcolumlabel option defines a user specified value for the first column field

`$setglobal gams2gams_startcolumlabel <#>`

The advancecolumlabel option has a default of 12 and should be used in rare cases. This option specifies how many characters are used for each column label and column value. The option has been created for situations where field lengths have to be large in order to accommodate long row labels but columns could be much smaller.

`$setglobal gams2gams_advancecolumlabel <#> `

The movecollabeltoright option moves only the column headers to the right as many spaces as specified

`$setglobal gams2gams_movecollabeltoright <#>`

The quotes option puts single quotes around all set labels

`$setglobal gams2gams_quotes <yes/no>`

The filename option supplies an output file name and switches of automatic naming of the output file. 

`$setglobal gams2gams_filename  <filename without extension>`

With a custom filename, all symbols of an individual gams2gams invocation will be appended to the same file. You can also include directories, e.g.: 

`$setglobal gams2gams_filename  .\mydata\datafile`   

# Examples

[example_gams2gams.gms](https://raw.githubusercontent.com/uwe-schneider/gams2gams/master/example_gams2gams.gms)


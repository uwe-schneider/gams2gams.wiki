Welcome to the gams2gams wiki!

# A GAMS utility to write GAMS data to external files

***


# Purpose

To write GAMS data to an external file in text format

# Minimum installation (no compilation)

Download gams2gams.gms file and place in .\inclib sub-directory of GAMS system directory

# Installation with compilation

Download compilation file (1_compile_gams2gams.gms)

Open 1_compile_gams2gams.gms in editor

Optional: Adjust scope of the interface (SCALAR maxcolcount, SET dimensions, SET arguments) - If you use higher values, the interface will be slower

Run 1_compile_gams2gams.gms in GAMS (This will install two file in the .\inclib subdirectory)

# Required Syntax

`$setglobal gams2gams_rowdim <#>`

`$libinclude gams2gams <parameter1> <parameter2>`

# Format Options 

The following options can be used to adjust the arrangement of data in the output file.

`$setglobal gams2gams_nd <#>`

`$setglobal gams2gams_nw <#>`

`$setglobal gams2gams_lw <#>`

`$setglobal gams2gams_tw <#>`

`$setglobal gams2gams_nj <#>`

`$setglobal gams2gams_lj <#>`

`$setglobal gams2gams_tj <#>`

`$setglobal gams2gams_startcolumlabel <#>`

`$setglobal gams2gams_advancecolumlabel <#> `

`$setglobal gams2gams_movecollabeltoright <#>`

`$setglobal gams2gams_quotes <yes/no> Example`

example_gams2gams.gms

# Legal Notice

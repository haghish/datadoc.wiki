*v. 1.0.1*

datadoc
=======

generates data documentation template based on CRAN's layout.

Syntax
------

> **datadoc** \[, replace\]

### Options

  Option      Description
  ----------- ----------------------------
  *replace*   replaces the existing file

Description
-----------

the output oncludes a markdown file and a stata help file. the command
requires a data to be loaded in the memory. If not, a template is
generated.

Example
-------

generate a data documentation template for **auto.dta**

         . sysuse auto, clear
         . datadoc 

Author
------

E. F. Haghish\
*haghish@med.uni-goesttingen.de*\
<https://github.com/haghish/echo>

License
-------

MIT License

------------------------------------------------------------------------

This help file was dynamically produced by [MarkDoc Literate Programming
package](http://www.haghish.com/markdoc/)

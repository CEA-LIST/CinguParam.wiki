# CinguParam #
CinguParam proposes to generate and store parameter sets for homomorphic encryption.

It also propose to estimate the security level of a parameter set.

Parameter sets are stored in xml files.


##databaseParam
# How to read filename?

Filename contain four input parameters.

## Generic:

* Multiplicative depth 
* Approximated security level   
* BKZ reduction model cost 
* HEAD commit ID 
* Pathname is in the directory databaseParam/<commit_id>/
* Filename is <mult_depth>_<bkz_cost_model>_<approx_secu>.xml

## Example:

* Multiplicative depth = 7
* Approximated security level = 128 
* BKZ reduction model cost = bkz_enum
* HEAD commit ID = 0b16750 
* Generation method = bitsizeinc
* Pathname is in the directory databaseParam/0b16750/
* Filename is 7_bkz_enum_128.xml


# Notes 

* Approximated security level is the highest value among 80 and multiples of 64 (128, 192, 256...) which is lower than estimated security level. 
* Estimated security level against primal uSVP attack is indicated in the xml file. 
* Other input parameters have default value given in the script genParam.sage. 




## License ##
CinguParam is released under the [CeCILL-C](licenseContent) license, a free software license adapted to both international and French legal matters that is fully compatible with the FSF's GNU/LGPL license.

## Acknowledgments ##
This open-source project is the result of the work done by the CEA-LIST crypto team but wouldn't have been possible without some great external collaborations. Check [here](acknowledgments) the list of people (and supporting research projects) which have contributed to one extent or another to Cingulata current version. 

## Contributing ##
If you would also like to contribute to CinguParam, we welcome any new initiative. So please feel free to make a pull-request and the changes will be merged into the upstream branch, after review, by the awesome admnistrators of the git-hub repository (aka Renaud and Sergiu). As a bare minimum, no update should break any of the existing compiler tests.  Of course, we'll be more than happy to have preliminary discussions on any new contributions.

For any issues, feature requests or new ideas, identified bugs and more, please create an issue and we will try to get back to you as soon as possible. 

## Contact ##

Main contact: Olivier Héron (olivier.heron@cea.fr).

##

# CinguParam #
CinguParam proposes to generate and store parameter sets for homomorphic encryption in a xml file.

It also permits to estimate the security level of a parameter set described in a xml file.

The security level is estimated against known LWE attacks using the [LWE-Estimator](https://bitbucket.org/malb/lwe-estimator), a Sage module which provides functions for estimating the concrete security of Learning with Errors instances.

Additionally, CinguParam contains a hardcoded database of parameters for Brakerski/Fan-Vercauteren (B/FV) homomorphic cryptosystem. The parameter sets generated with CinguParam can be used in [Cingulata](https://github.com/CEA-LIST/Cingulata), a compiler toolchain and RTE for running C++ programs over encrypted data by means of fully homomorphic encryption techniques.

It consists of an  **incomplete** database of parameter sets for:
* 1≤L≤20 (L refers to the multiplicative depth)
* Desired security levels: 80 , 128, 192, 256. For ANSSI, security must be at least 100.
* Four BKZ reduction cost models, from the more optimistic to the more pessimistic:
     * BKZ Enum
     * BKZ Sieve
     * Core Sieve
     * Q-Core Sieve

Around half of these 320 instances lead to non-practical parameters. This is due to:
* Implementation choice: B/FV in Cingulata where parameters n and q are powers of 2
* Algorithm choice: \[1] which is **compliant with hardness reduction** (see [2]), and for which, error standard deviation is fixed to 2√n) 



[1] Bonnoron, Guillaume. A journey towards practical Fully Homomorphic Encryption. PhD Thesis, chapter 5, algorithm 5.9, p.76, 2018.

[2] Peikert, Chris. "How (not) to instantiate ring-LWE." International Conference on Security and Cryptography for Networks. Springer, Cham, 2016.

There is a **gap**. That is, estimated security is much bigger (more than
64 bits) than desired security.


The LWE-Estimator is regularly updated. In return, CinguParam proposes a script to automatize update of parameters. 

The repository contains four directories, described below:
* databaseParam
* estimateParam
* generateParam
* securityEstimation

# Requirements

* g++ (>=6)

To update gcc and g++ on Ubuntu 16.04, you can do the following:

```sh
$ sudo add-apt-repository ppa:ubuntu-toolchain-r/test
$ sudo apt-get update
$ sudo apt-get install gcc-6 g++-6
$ sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 60 --slave /usr/bin/g++ g++ /usr/bin/g++-6
```


# databaseParam

### Short Description

This directory contains parameter sets generated with CinguParam. At top level, the directory contains subdirectories whose name indicate the LWE-Estimator commit ID used to generate them. The file update_history indicate the history of IDs.  

## How to read filename?

Filename contain four input parameters.

### Generic:

* Multiplicative depth 
* Approximated security level   
* BKZ reduction model cost 
* HEAD commit ID 
* Pathname is in the directory databaseParam/\<commit_id\>
* Filename is \<mult\_depth\>\_\<bkz\_cost\_model\>\_\<approx\_secu\>.xml

### Example:

* Multiplicative depth = 7
* Approximated security level = 128 
* BKZ reduction model cost = bkz_enum
* HEAD commit ID = 0b16750 
* Generation method = bitsizeinc
* Pathname is in the directory databaseParam/0b16750/
* Filename is 7_bkz_enum_128.xml


## Notes 

* Approximated security level is the highest value among 80 and multiples of 64 (128, 192, 256...) which is lower than estimated security level. 
* Estimated security level against primal uSVP attack is indicated in the xml file. 
* Other input parameters have default value given in the script genParam.sage. 


# estimateParam

### Short Description

This directory contains program to estimate the security of parameter sets against different LWE attacks and to sort the attacks depending their estimation cost.

## Tools:

* checkSecu
* sortAttack

These tools makes use of the xml database contained in the directory databaseParam. 


### checkSecu

Goal: It serves to check estimated security level of parameters contained in xml files. Security is estimated against primal_uSVP, dual_scale, primal_decode attacks. It is used to check generated parameters are still secure.

Output directory: securityEstimation

Usage:

```sh
$ commit_id=$(git ls-remote https://bitbucket.org/malb/lwe-estimator.git HEAD | awk '{print $1}'  | cut -c-7 )
$ g++ -fopenmp  -lpugixml -o checkSecu checkSecu.cpp -lboost_filesystem -lboost_system && ./checkSecu 2>&1 | tee -a ../databaseParam/check/${commit_id}_estimate_lwe
```

### sortAttack

Goal: It permits to determine the best estimated attack against a parameter set according lwe-estimator (HEAD commit). It is used to check primal_uSVP is the best attack against generated parameter by our algorithm  as we notice experimentally.

Output directory: securityEstimation

Usage:


```sh
$ bash sortAttack.sh
```

# generateParam


### Short Description

This directory contains program to generate a database of parameter sets and to automatically update it if a new commit of the LWE-Estimator is available.
## Tools:

* automatizeUpdate
* updateParam

These tools makes use of the xml database contained in the directory databaseParam. 


### updateParam

Goal: It enables to update the database when lwe-estimator HEAD commit ID is modified. Security is estimated against primal_uSVP attack. Heuristic : Primal_uSVP is the best attack against parameters generated by the algorithm used in genParam.sage according to lwe-estimator. 
 
Output directory: databaseParam

Usage:

```sh
$ g++ -fopenmp -o updateParam updateParam.cpp && ./updateParam -lboost_system -lboost_filesystem
```


### automatizeUpdate

Goal: It is written to permit automatic regular update of parameter sets if the LWE-Estimator HEAD has been updated.

Requirement : activate and enable cron service, edit crontab 

Usage:

```sh
$ sudo systemctl enable --now cronie # (on ArchLinux)
$ sudo systemctl enable --now cron # (on Debian, Ubuntu)
$ crontab -e # This command permits to edit crontab. An example is given below.
```

Example:
To execute automatizeUpdate each Saturday at 6am, add this line.
Note that cron requires that each entry in a crontab end in a newline character.
```cron
0 10 * * 6 bash [REPOSITORY DIRECTORY]/generateParam/automatizeUpdate.sh
```

# securityEstimation

### Short Description

This directory contains the result of security estimations and the ranking of considered LWE attacks estimation cost on the parameter sets in the database depending on the commit ID of the LWE-Estimator.


## File A:  \<commit-id\>\_estimate\_lwe

File A contains the estimation cost by lwe-estimator (source: https://bitbucket.org/malb/lwe-estimator) for different attacks against each parameter set in the directory xml/\<commit-id\>.

More precisely, the results concern three attacks : 
* primal_usvp
* dual_scale
* primal_decode

It is in raw format and we use it to obtain File B.

### How to get it?
 
```sh
$ cd ../estimateParam
$ commit_id=$(git ls-remote https://bitbucket.org/malb/lwe-estimator.git HEAD | awk '{print $1}'  | cut -c-7 )
$ g++ -fopenmp -lpugixml -o checkSecu checkSecu.cpp -lboost_filesystem -lboost_system && ./checkSecu 2>&1 | tee -a ../security_estimation/${commit_id}_estimate_lwe
```

## File B: \<commit-id\>\_sorted\_attack\_cost

File B contains the attack cost
-sorted by number of bits of security, into ascending order
-for each parameter set in the directory xml/\<commit-id\>.

### How to get it?

```sh
$ cd ../estimateParam
$ bash sortAttack.sh
```




## Comment [june 2018]

Current results indicate primal_usvp is the best attack against all parameter set obtained by our script genParams.sage, according to lwe-estimator tool. 
In the generation script, we only consider primal_usvp attack to estimate security.
This is only heuristic .
 
We added two programs in "../script" directory : checkSecu.cpp and sortAttack.sh.
They permit to check if our heuristic is valid when new parameter set are generated.

* To see parameter sets for which primal_usvp is not the unique best attack, in terms of estimated bits of security with lwe-estimator tool.

```sh
$ commit_id=$(git ls-remote https://bitbucket.org/malb/lwe-estimator.git HEAD | awk '{print $1}'  | cut -c-7 )
cat ${commit_id}_sorted_attack_cost | \grep -v ^usvp
```

Other approaches can be adopted to generate secure paramters and there is no argument to consider only primal_usvp attack, in the general case.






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

# Introduction #

The following packages are needed before installing Flyspeck.

  * Objective Caml
  * Camlp5 parser
  * HOL Light
  * Isabelle/HOL (This is only required for the tame graph classification part of the proof.)


## Quick Unix installation ##

If you are running Linux, there is a useful 
[installation script](https://bitbucket.org/akrauss/hol-light-workbench) that compiles and installs
HOL Light, including compatible versions of OCaml and Camlp5. With some editing of the script, it should work on other Unix-like systems.

## HOL Light ##

  * [HOL Light download page](https://code.google.com/p/hol-light/)
  * This [README file](https://github.com/gilith/hol-light/blob/master/README) has detailed installation instructions covering Objective Caml, Camlp5, and HOL Light.
 

## Isabelle/HOL ##

  * [Isabelle download page](https://isabelle.in.tum.de/) and [installation](https://isabelle.in.tum.de/installation.html)
  * [archive of formal proof Flyspeck 1: tame graphs](http://afp.sourceforge.net/entries/Flyspeck-Tame.shtml)  (These are the files related specifically to Flyspeck.)

## Flyspeck ##

 Checkout the Flyspeck project from the this github repository. 

```
# Non-members may check out a read-only working copy anonymously over HTTP.
svn checkout http://flyspeck.googlecode.com/svn/trunk/ flyspeck-read-only
```

### Verification of the Main Statements of Flyspeck ###

The [following project file](/flyspeck/flyspeck/tree/master/text_formalization/build/ocamlinit_hol_light.ml) goes through a typical load sequence up through the formal proof of (the weak version of) the main statement ```(chk_weak_main_statement)``` of the Kepler conjecture.  It also gives the script to load the strong version of the main statement ```(chk_strong_main_statement)``` and to import the the nonlinear inequalities ```(chk_nonlinear_inequalities)``` into a single session of HOL Light.

```
text_formalization/build/ocamlinit_hol_light.ml
```

### Cloud Computations of Nonlinear Inequalities of Flyspeck ###

The [following file](/flyspeck/flyspeck/tree/master/azure) gives instructions for redoing the cloud computations of the nonlinear inequalities.  This takes about 5000 CPU hours.

```
azure/README.md
```

### Auditing the Flyspeck Project ###

The [following file](/flyspeck/flyspeck/tree/master/text_formalization/general/audit_formal_proof.hl) follows the outline of the publication "A Formal Proof of the Kepler Conjecture" and gives the correspondence between results stated in the publication and formalizations in the project.


```
text_formalization/general/audit_formal_proof.hl
```
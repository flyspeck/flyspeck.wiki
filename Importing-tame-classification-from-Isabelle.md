# Comparison of Isabelle and HOL Light versions of tame graph classification

# Introduction 

We give a comparison of the tame graph classification in two systems: Isabelle/HOL and HOL Light.

We'll assume that you have a copy of the Flyspeck project code on your computer. Just click on the source tab to get it.
 
The Isabelle/HOL [tame classification code ](http://afp.sourceforge.net/entries/Flyspeck-Tame.shtml) is available from sourceforge.  We'll assume that you have [downloaded it](http://afp.sourceforge.net/release/afp-Flyspeck-Tame-current.tar.gz) and placed it in a directory with path called _isabelle-path._


# Comparing archives of formal proofs 

### comparing stored files in Isabelle/HOL and HOL Light

The tame graph classification theorem roughly states that any tame graph is isomorphic to one appearing in an explicit list, called the archive.  The list is contained in four separate files Trig.ML, Quad.ML, Pent.ML, and Hex.ML.  To see that Isabelle/HOL and HOL Light use the same lists, run diff in a shell:

```
diff flyspeck-path/formal_graph/archive/Tri.ML  isabelle-path/Flyspeck-Tame/Archives/Tri.ML 
```

In fact, the files Tri.ML in the two projects have the same md5 hash:
```
md5 flyspeck-path/formal_graph/archive/Tri.ML
ba95387ca9646d899f615b004ffcefc5
```

Check Quad.ML, Pent.ML, and Hex.ML in the same way.

### comparing loaded HOL Light against the stored `*.ML` files

Next it is necessary to check that the tame lists are the same in the loaded Flyspeck project as in the ML files Tri.ML, etc.  This requires tame/good_list_archive.hl to be loaded, which is done when the strong version of the main statement is loaded, as described in _text_formalization/build/ocamlinit_hol_light.ml._ We assume that has been done.

The function _convert_archive_ translates the ML to Ocaml, then uses _eval_ to create new values _arc3, arc4, arc5, arc6_ from the files `*.ML`.  The following returns true if the lists are identical.

```
flyspeck_needs "../formal_graph/archive/make_archive.hl";;
Make_archive.convert_archive (archive_dir^"/Tri.ML") 3;;
Make_archive.convert_archive (archive_dir^"/Quad.ML") 4;;
Make_archive.convert_archive (archive_dir^"/Pent.ML") 5;;
Make_archive.convert_archive (archive_dir^"/Hex.ML") 6;;
let test_archive_list = 
  (map snd Good_list_archive.archive_list = (arc3 @ arc4 @ arc5 @ arc6));;
```

# Translation Notes

The project file ```tame/import_tame_classification.hl``` gives the definitions used to import the tame classification result from Isabelle.  The file ```formal_graph/isabelle_hollight_translation.hl``` gives a  line by line comparison of relevant definitions in Isabelle/HOL with their counterparts in HOL Light.
By stepping through the file, each pair of definitions is shown.

Specifications require extra care.  For example, the ```head``` of a list is given as a specification rather than a definition in both proof assistants, so that for example, the head of the empty list is not explicitly defined.  Behind the scenes, the axiom of choice is used to choose an arbitrary value for the head of an empty list.  The translation that we give is restricted to the behavior of ```head``` on nonempty lists.  A few other specifications are similarly restricted in their translation.  

A few types have been simplified in the translation to HOL Light, but always in a way that is faithful to the  meaning.  For example,  Isabelle declares 
```
datatype facetype = Final | Nonfinal
```
The translation maps ```facetype``` to ````:bool````, sending ```Final``` to ````T```` and ```Nonfinal``` to ````F````.  To give another example, Isabelle declares
```
type_synonym vertex = "nat"

datatype face = Face "(vertex list)"  facetype

datatype graph = Graph "(face list)" "nat" "face list list" "nat list"
```
and the type ```graph```  translates in HOL Light simply to the type
```
`:((num list#bool) list) # num # (((num list#bool) list) list) # num list`
```

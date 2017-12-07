Dec 7th.
->Working with a single molecule
-->Loading, Displaying
  Ubiquitin is a small protein responsible for labeling proteins for degradation, and is found in all eukaryotes with nearly identical sequences and structures.
  Note that when you select the file, you will be back in the Molecule File Browser window. In order to actually load the file you have to press Load (Fig. 4(d)). Do not forget to do this!
  VMD can download files from PBD automatically as requested. (when connection is available)
 ** It should be noted that these actions performed with the mouse only change your viewpoint and do not change any of the atomic coordinates associated with the molecule.**
-->Graphical Representations
 ** Each representation is defined by four main parameters: the selection of atoms included in the representation, the drawing style, the coloring method, and the material. **
  Remember to * press the Apply button or hit the Enter/Return key on your keyboard
  Lysines play a fundamental role in the configuration of polyubiquitin chains.
-->Sequence Viewer Extension
  B-value field (temperature factor)


Command line:
  set sel1 [atomselect top "resid 205 and chain A"]
  set prot [atomselect 0 "protein"]
  measure center $sel1 weight mass
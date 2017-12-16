Dec 08th
export VMD="/Applications/VMD*/Contents/vmd/vmd_MACOSXX86"
->system file writing failed on MacPro!
**ls -a
  create a ".profile" file (should have been existed there?)
  write "export VMD="/Applications/VMD*/Contents/vmd/vmd_MACOSXX86"
  Doesn't work!**

Dec 12nd
Q:"vmd > Warning) multiplot: Data vector empty, ignoring plot!"
  What does this mean?
Q: rm a file with "()" in the name: failed!
Q:
**Command line:
  gmx rmsf -f run_holo.xtc -s run_holo.tpr -o rmsf_output1_m205p_holo.xvg -dt 900 -res -fit

Reading file run_holo.tpr, VERSION 2016.3 (single precision)
Reading file run_holo.tpr, VERSION 2016.3 (single precision)
Select group(s) for root mean square calculation
Group     0 (         System) has 159959 elements
Group     1 (        Protein) has 27795 elements
Group     2 (      Protein-H) has 15015 elements
Group     3 (        C-alpha) has  1555 elements
Group     4 (       Backbone) has  4665 elements
Group     5 (      MainChain) has  6225 elements
Group     6 (   MainChain+Cb) has  7750 elements
Group     7 (    MainChain+H) has  7695 elements
Group     8 (      SideChain) has 20100 elements
Group     9 (    SideChain-H) has  8790 elements
Group    10 (    Prot-Masses) has 25405 elements
Group    11 (    non-Protein) has 132164 elements
Group    12 (          Other) has 16107 elements
Group    13 (            PFL) has   195 elements
Group    14 (           POPC) has 15912 elements
Group    15 (             NA) has    69 elements
Group    16 (             CL) has    89 elements
Group    17 (          Water) has 115899 elements
Group    18 (            SOL) has 115899 elements
Group    19 (      non-Water) has 44060 elements
Group    20 (            Ion) has   158 elements
Group    21 (            PFL) has   195 elements
Group    22 (           POPC) has 15912 elements
Group    23 (             NA) has    69 elements
Group    24 (             CL) has    89 elements
Group    25 ( Water_and_ions) has 116057 elements**
  ->Why there are two groups named "PFL"?
  ->My choice: Group3, C-alpha

Q: If I don't save the pdb file in VMD after editing it, am I changing the original file?
Q: I ran RMSD on m205p apo. Why are the first several lines of .agr shown like this? ("holo")
** @type xy**
**@title "Rmsd vs Frame "(protein and name CA) and noh""**
**@s0 legend "m205p_holo.pdb (0)"**
 ->You used the wrong file...

Dec 13th:
Q: Why do you need to calculate the shape of the pocket and how do you do that?
Q: How to calculate the standard variation of RMSD?
Observation: for the matrix file got from RMSD, some excel version can recognize it as 2 columns but some cannot.

Dec 16th:
Q: What does the time restrain in cmx RMSF mean?
E.g. (python plot): 
`t1=[50,120,150,200]
t2=[0,0.1,0.2,0.3]
ax.plot(t1,t2,'k--')
ax.plot((6,0.1),(200,0.3),'k--')`
_**t1,t2->works; two dots->dozens't work**_
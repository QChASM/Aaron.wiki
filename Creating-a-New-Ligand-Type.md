=Overview=
AaronTools has a number of ligands included in a built-in [[Ligand Library]].
However, if you wish to screen custom ligands these can be easily added to your [[Personal Aaron Libary]].

=Adding Ligand to $HOME/AARON_libs/Ligands=
XXX

Once you have added the new ligand(s) to $HOME/AARON_libs/Ligands, you can use these in an AARON input file like you would any of the built-in ligands.

If you would like others to use your ligands, they will need to be added to $QCHASM/AaronTools/Ligands.

==Ligand Naming==
By default, AaronTools will search for ligands in the following order:
#$HOME/AARON_libs/Ligands
#QCHASM/AaronTools/Ligands
So, if you create a new ligand with the same name as one in the built-in AARON ligand library, you new ligand will be used rather than the built-in one.
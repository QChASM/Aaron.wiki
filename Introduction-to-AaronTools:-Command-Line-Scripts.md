AaronTools provides a collection of [[Command-line Scripts]] for automating routine tasks encountered when running quantum chemistry computations.

These scripts can be used on the command-line or incorporated into other workflows.

# Examples
## Extracting the geometry from a G09 output file

## Adding substituents to a simple geometry
## Mapping a new ligand onto a previously computed structure
Starting from a set of coordinates following AaronTools conventions (substrate atoms, then metal center, then ligand), you can replace the ligand with any ligand in the [[Ligand Library]].

For example, suppose the following structure, which is a TS for a Rh-catalyzed hydrogenation of an enamide using an achiral ZDMP ligand from [REF], saved as ts1.xyz.

![ts1](https://github.com/QChASM/Aaron/blob/master/images/ts1.png)

The following will replace ZDMP with (R,R)-Me-BPE:
 map_ligand ts1.xyz –l RR-Me-BPE –o ts2.xyz

This will write the coordinates for the following structure as ts2.xyz:
![ts2](https://github.com/QChASM/Aaron/blob/master/images/ts2.png)

## Adding substituents to a 'catalysis' object
Starting from a set of coordinates following AaronTools conventions (substrate atoms, then metal center, then ligand), you can replace hydrogens or substituents with substituents found in the [[Substituent Library]].  If these substitutions occur on the ligand, you can either specify the atom number of the first atom of the substituent (the atom connected to the rest of the ligand) or by name.

For instance, starting with ts2.xyz from above, you can replace all methyl groups on the ligand with Ph:
 cat_substitute ts2.xyz –l Me=Ph –o ts3.xyz
This will result in the following structure being written to ts3.xyz

Alternatively, you could replace atoms hydrogens 7 and 8 of the substrate with Me groups:
 cat_substitute ts2.xyz -s 7,8=Me -o ts4.xyz
which will write the following structure to ts4.xyz

## Generating a library of substituted structures from a previously computed structure

## Aligning two structures based on the RMSD
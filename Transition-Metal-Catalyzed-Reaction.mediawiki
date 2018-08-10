Using AARON for transition metal catalyzed reactions is very similar to the organocatalyzed reactions shown in [[Introduction to AARON: Screening Ligands]] and [[Introduction to AARON: Screening Substrates]].
The only difference is that you need to include additional keywords to define the basis set and ECP for the metal.

As an example, consider the Ir-catalyzed CH functionalization of XXX.
[Example]

There are only two TS structures in the TS template library, corresponding to activation of HX or HX.

We will compute these two TS structures at the M06-2X/6-31G/LANL2DZ level of theory for both the original substrate and one with a Me replaced with CF3.

==AARON Input File==
reaction_type=Ir-Indole
template=CH3
temperature=313.15
solvent=gas
low_method=PM6
method=M06
basis=tm LanL2DZ
ecp=tm LanL2DZ
basis=6-31G**
denfit=0
charge=1
mult=1
wall=24
&Ligands
Lig1: None
&
&Substrates
Sub22: 25=CF3
&

Note that we include two basis set lines:

<code>basis=tm LanL2DZ</code> and <code>ecp=tm LanL2DZ</code> requests that LANL2DZ basis set and ECP be used for any transition metal (tm; alternatively, we could have specified Ir here). 

<code>basis=6-31G**</code> requests 6-31G** for all non-metal atoms.

If desired, we could also specify different basis functions for different elements:
 basis=6-31G**
 basis=N 6-31+G**
The only drawback here is that this would not work if some of the systems did not include any nitrogen atoms.
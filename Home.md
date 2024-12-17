# Overview

**PDBCharges** is a web application providing partial atomic charges of protein structures from the [Protein Data Bank](https://onlinelibrary.wiley.com/doi/full/10.1002/pro.3289). The charges are computed by the [semiempirical quantum mechanical methods GFN1-xTB](https://pubs.acs.org/doi/10.1021/acs.jctc.7b00118) and reproduce the PBE0/TZVP/CM5 charges. Before computation of the charges, hydrogens are added to the structure by [Hydride](https://almob.biomedcentral.com/articles/10.1186/s13015-022-00215-x) and [MoleculeKit](https://pubs.acs.org/doi/abs/10.1021/acs.jctc.6b00049) at pH 7.2. The positions of the added hydrogens are also optimized using the [GFN-FF force-field](https://onlinelibrary.wiley.com/doi/full/10.1002/anie.202004239). 


# Main Page

The main page allows uploading the chosen structure from PDB. The structure must be defined by its PDB ID:

![image](https://github.com/user-attachments/assets/c5053bac-e63e-4a64-8d72-e6e852361c93)

The PDB ID of the protein can be obtained directly from PDB. Here, you can search for your protein. Examples of PDB IDs, which are accepted by PDBCharges: 1alf, 2pws, or 6wlv. PDB ID can be lowercase or uppercase. 

By clicking on the "Get charges" button, the user is redirected to the results page for that protein. 

The Main page also offers three use cases – proteins, which partial atomic charges provide interesting information for the research community.


# Calculation results page

The result page includes visualisation of the charged structure and a download data section. 

## Visualization of the structure

**PDBCharges** integrates Mol* viewer [Sehnal2021](https://doi.org/10.1093/nar/gkab314) to show the calculated charges. The user can select three different visualisation modes:

* Cartoon (Figure 1, left), in which the colour of individual amino acids is determined by the sum of charges on its atoms.
* Surface (Figure 1, middle), in which the protein surface is coloured by partial atomic charges of the nearest atom.
* Ball & Stick (Figure 1, right), in which the individual atoms are coloured according to their partial atomic charges.


![image](https://github.com/user-attachments/assets/b17a0fec-b2f6-471c-983d-590714d132bc)
![image](https://github.com/user-attachments/assets/44eaf908-14bb-4722-b039-0eedf4565a04)
![image](https://github.com/user-attachments/assets/c44860ce-2a0b-4494-83f5-84a5cda72c15)

> Figure 1: Visualization of PIN5 protein partial atomic charges (UniProt code Q9FFD0): Cartoon mode (left), Surface mode (middle), Ball & Stick mode (right).

The redder the colour, the more negative the charge, and the bluer the colour, the more positive the charge. The colouring can be relative (according to the highest absolute value of a computed charge) or absolute (the user can specify the range).


# Results download

The ”Download charges and protonated structure” button allows the user to download a ZIP file containing four files, specifically:

* PDB file contains coordinates of the protonated structure in PDB format.
* mmCIF file contains coordinates of the protonated protein in mmCIF format and calculated charges. In particular, it defines the following categories:

```

```

* TXT file contains charges of atoms present in the protonated structure. Spaces separate individual values. The charges are ordered by indices of the atoms for which they were computed.

* PQR file contains information about the coordinates and charges of the protonated structure. It is similar to PDB, with the two last columns changed to partial atomic charge and atomic radius.

```

```

The PQR file can also be used to visualize charges in other software tools. For example, in PyMol, the structure can be coloured according to its charges this way:

```
alter all, b=partial_charge cmd.spectrum("b", "blue_white_red", "all", minimum=-1, maximum=1)
```
or this way:

```
cmd.spectrum("partial_charge", "blue_white_red", "all", minimum=-1, maximum=1)
```

# Limitations

# Browser compatibility

| OS      | Version      | Chrome | Firefox | Edge | Safari |
|---------|--------------|--------|---------|------|--------|
| Linux   | Fedora 37    |        |         |      |        |
| Windows | Windows 10   |        |         |      |        |
| MacOS   | Big Sur 11.6 |        |         |      |        |



# Bug reporting

If you encounter an error or have an idea for an improvement, please send a report to Ondrej Schindler ([ondrej.schindler@mail.muni.cz](mailto:ondrej.schindler@mail.muni.cz)) or open a [GitHub issue](https://github.com/sb-ncbr/PDBCharges_website/issues). Thank you!


# References

[Grimme2017] Grimme, S., Bannwarth, Ch., Shushkov, P. (2017). A Robust and Accurate Tight-Binding Quantum Chemical Method for Structures, Vibrational Frequencies, and Noncovalent Interactions of Large Molecular Systems Parametrized for All spd-Block Elements (Z = 1–86). J. Chem. Theory Comput. 2017, 13, 5, 1989–2009.

[Doerr2016] Doerr, S., Harvey, M. R., Noé, F., De Fabritiis, G. (2016). HTMD: High-Throughput Molecular Dynamics for Molecular Discovery. J. Chem. Theory Comput. 2016, 12, 4, 1845–1852.

[Sehnal2021] Sehnal, D., Bittrich, S., Deshpande, M., Svobodová, R., Berka, K., Bazgier, V., ... & Rose, A. S. (2021). Mol* Viewer: modern web app for 3D visualization and analysis of large biomolecular structures. Nucleic Acids Research, 49(W1), W431-W437.




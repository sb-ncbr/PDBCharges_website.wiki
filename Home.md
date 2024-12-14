# Overview
![image](https://github.com/user-attachments/assets/1b6cef36-d80e-495a-a49a-b157e5eeb67e)

**PDBCharges** is a web application providing partial atomic charges of protein structures from the [Protein Data Bank](https://onlinelibrary.wiley.com/doi/full/10.1002/pro.3289). The charges are computed by the [the semiempirical quantum mechanical methods GFN1-xTB](https://pubs.acs.org/doi/10.1021/acs.jctc.7b00118) and reproduce the PBE0/TZVP/CM5 charges. Before computation of the charges, hydrogens are added to the structure by [MoleculeKit](https://pubs.acs.org/doi/abs/10.1021/acs.jctc.6b00049) and TODO at pH 7.2. This website is free and open to all users and there is no login requirement. Source codes are freely available at [GitHub](https://github.com/sb-ncbr/PDBCharges_website).


# Main Page

The main page allows uploading the chosen structure from the [Protein Data Bank](https://onlinelibrary.wiley.com/doi/full/10.1002/pro.3289). At the centre of the main page, the panel for uploading molecules of one molecular structure at a time is placed. The structure must be defined by its PDB Entry (PDB ID). This specific entry can be obtained from the PDB database by searching the protein of your interest. 

By clicking on the “Get charges” button, the computation of charges starts using the default settings (_i.e., physiological pH 7.2 ???_). Subsequently, the user is redirected to the result page.

The Main page also offers three use cases – proteins, whose partial atomic charges provide interesting information for the research community.


# Calculation results page

The result page includes information about the charge calculation process, a visualisation of the charged structure and a download data section. (_TODO inak prepísať_)


## Information about the charge calculation process

At the top of the page, there is information about the structure, namely the PDB ID of the molecule, Number of atoms, Number of atoms with uncalculated charge and Total charge. (Figure xx)


## Visualization of the structure

**PDBCharges** integrates Mol* viewer [Sehnal2021](https://doi.org/10.1093/nar/gkab314) to show the calculated charges. The user can select three different visualisation modes:

* Cartoon (Figure 1, left), in which the colour of individual amino acids is determined by the sum of charges on its atoms.
* Surface (Figure 1, middle), in which the protein surface is coloured by partial atomic charges of the nearest atom.
* Ball & Stick (Figure 1, right), in which the individual atoms are coloured according to their partial atomic charges.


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




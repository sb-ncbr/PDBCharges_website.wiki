# Overview

**PDBCharges** is a web application providing partial atomic charges of protein structures from the [Protein Data Bank](https://www.ebi.ac.uk/pdbe/). The charges are computed by the [semiempirical quantum mechanical methods GFN1-xTB](https://pubs.acs.org/doi/10.1021/acs.jctc.7b00118) and reproduce the PBE0/TZVP/CM5 charges. Before computation of the charges, hydrogens are added to the structure by [Hydride](https://almob.biomedcentral.com/articles/10.1186/s13015-022-00215-x) and [MoleculeKit](https://pubs.acs.org/doi/abs/10.1021/acs.jctc.6b00049) at pH 7.2. The positions of the added hydrogens are also optimized using the [GFN-FF force-field](https://onlinelibrary.wiley.com/doi/full/10.1002/anie.202004239). 


# Main Page

The main page allows uploading the chosen structure from PDB. The structure must be defined by its PDB ID:

![image](https://github.com/user-attachments/assets/c5053bac-e63e-4a64-8d72-e6e852361c93)

The PDB ID of the protein can be obtained directly from PDB. Here, you can search for your protein. Examples of PDB IDs, which are accepted by PDBCharges: 1alf, 2pws, or 6wlv. PDB ID can be lowercase or uppercase. 

By clicking on the "Get charges" button, the user is redirected to the results page for that protein. 

The Main page also offers three use cases – proteins, which partial atomic charges provide interesting information for the research community.


# Calculation results page

The result page includes visualisation of the charged structure and a download data section. 

## Visualization of the structure

**PDBCharges** integrates Mol* viewer ([Sehnal2021](https://doi.org/10.1093/nar/gkab314)) to show the calculated charges. The user can select three different visualisation modes:

* Cartoon, in which the colour of individual amino acids is determined by the sum of charges on its atoms.
* Surface, in which the protein surface is coloured by partial atomic charges of the nearest atom.
* Ball & Stick, in which the individual atoms are coloured according to their partial atomic charges.

The redder the colour, the more negative the charge, and the bluer the colour, the more positive the charge. The colouring can be relative (according to the highest absolute value of a computed charge) or absolute (the user can specify the range).

# Results download

The ”Download charges and protonated structure” button allows the user to download a ZIP file containing two files, specifically:

* mmCIF file contains coordinates of the protonated structure and partial atomic charges.
* Json file containing possible warning messages for individual residues. These warnings alert the user that the structure or calculated partial atomic charges may be incorrect. 


# Charge calculation process
The calculation of partial atomic charges has three phases:

1) Preparation of the structure, in which the structure is first fixed using PDBFixer and then hydrogens are added to it using the Hydride and MoleculeKit libraries. The formal charges of the protein are determined by the Moleculekit library. The formal charges of heteroresidues are taken from the CCD dictionary and enriched with charges from Dimorphite-DL.

2) Optimization of hydrogens, in which the positions of the added hydrogens are optimized using the GFN-FF force-field. A divide-and-conquer approach is used for speed-up.

3) Calculation of partial atomic charges, in which partial atomic charges are calculated for the structure. The charges are computed by the [semiempirical quantum mechanical methods GFN1-xTB](https://pubs.acs.org/doi/10.1021/acs.jctc.7b00118) and reproduce the PBE0/TZVP/CM5 charges. A divide and conquer approach is used for the acceleration.



# Limitations

* **PDBCharges** cannot provide charges for structures that cannot be saved in the PDB file (contain more then 99999 atom).
* **PDBCharges** cannot provide charges for structures, which contains serious errors.

# Browser compatibility

| OS      | Version      | Chrome | Firefox | Edge | Safari |
|---------|--------------|--------|---------|------|--------|
| Linux   | Ubuntu 24.04 |   131  |   133   | 131  |  n/a   |
| Windows | Windows 10   |        |         |      |        |
| MacOS   | Big Sur 11.6 |        |         |      |        |



# Bug reporting

If you encounter an error or have an idea for an improvement, please send a report to Ondrej Schindler ([ondrej.schindler@mail.muni.cz](mailto:ondrej.schindler@mail.muni.cz)) or open a [GitHub issue](https://github.com/sb-ncbr/PDBCharges_website/issues). Thank you!


# References

[Grimme2017] Grimme, S., Bannwarth, Ch., Shushkov, P. (2017). A Robust and Accurate Tight-Binding Quantum Chemical Method for Structures, Vibrational Frequencies, and Noncovalent Interactions of Large Molecular Systems Parametrized for All spd-Block Elements (Z = 1–86). J. Chem. Theory Comput. 2017, 13, 5, 1989–2009.

[Doerr2016] Doerr, S., Harvey, M. R., Noé, F., De Fabritiis, G. (2016). HTMD: High-Throughput Molecular Dynamics for Molecular Discovery. J. Chem. Theory Comput. 2016, 12, 4, 1845–1852.

[Sehnal2021] Sehnal, D., Bittrich, S., Deshpande, M., Svobodová, R., Berka, K., Bazgier, V., ... & Rose, A. S. (2021). Mol* Viewer: modern web app for 3D visualization and analysis of large biomolecular structures. Nucleic Acids Research, 49(W1), W431-W437.




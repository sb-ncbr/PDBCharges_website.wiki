<div align="center">
  <br>
  <a href="https://github.com/sb-ncbr/PDBCharges_website"><img src="https://github.com/sb-ncbr/PDBCharges_website/blob/main/app/static/assets/logo.png" alt="AlphaCharges" width="220"></a>
  <br>
</div>

# Overview

**PDBCharges** is a web application providing partial atomic charges of protein structures from the [Protein Data Bank](https://www.ebi.ac.uk/pdbe/). The charges are computed by the [semiempirical quantum mechanical methods GFN1-xTB](https://pubs.acs.org/doi/10.1021/acs.jctc.7b00118) and reproduce the PBE0/TZVP/CM5 charges. Before computation of the charges, hydrogens are added to the structure by [Hydride](https://almob.biomedcentral.com/articles/10.1186/s13015-022-00215-x) and [MoleculeKit](https://pubs.acs.org/doi/abs/10.1021/acs.jctc.6b00049) at pH 7.2. The positions of the added hydrogens are also optimized using the [GFN-FF force field](https://onlinelibrary.wiley.com/doi/full/10.1002/anie.202004239). 


# Main Page

The main page allows uploading the chosen structure from PDB. The structure must be defined by its PDB ID:

![image](https://github.com/user-attachments/assets/c5053bac-e63e-4a64-8d72-e6e852361c93)

The PDB ID of the protein can be obtained directly from PDB. Here, you can search for your protein. Examples of PDB IDs, which are accepted by PDBCharges: [1alf](https://pdbcharges.biodata.ceitec.cz/results?code=1alf), [2pws](https://pdbcharges.biodata.ceitec.cz/results?code=2pws), or [6wlv](https://pdbcharges.biodata.ceitec.cz/results?code=6wlv). PDB ID can be lowercase or uppercase. 

By clicking on the _Get charges_ button, the user is redirected to the results page for that protein. 

The Main page also offers three use cases – proteins, which partial atomic charges provide interesting information for the research community.


# Calculation results page

The result page includes visualisation of the charged structure and a download data section. 

## Summary information about the structure and its partial atomic charges
This information consists of the PDB ID of the structure, its number of atoms, total charge and number of atoms for which the partial atomic charge calculation failed (see Limitations). An example of the information is the following:

![image](https://github.com/user-attachments/assets/2bd520b1-077d-412a-9128-68a1458e47d3)


## Visualization of the structure

**PDBCharges** integrates [Mol* viewer](https://doi.org/10.1093/nar/gkab314) to show the calculated charges. The user can select three different visualisation modes:

* **Cartoon**, in which the colour of individual amino acids is determined by the sum of charges on its atoms.
* **Surface**, in which partial atomic charges of the nearest atom colour the protein surface.
* **Ball & Stick**, in which the individual atoms are coloured according to their partial atomic charges.

It is also possible to hide water molecules (**Show water**) for a clearer view of protein structure. This is especially recommended for surface visualization of protein molecules. 

![image](https://github.com/user-attachments/assets/d1d4c38a-6d2c-446f-9f78-ca91dd151f5d)
Figure 1: Visualisation of the molecule with PDB entry 1uzv in the surface mode **with** (left) and **without** (right) water molecule.

Users can select from various methods to colour the molecule to suit their specific application needs.
* **Structure (chain ID)**, in which colour is set by chain ID. 
* **Structure (uniform)**, in which colour is set by element symbol.
* **Charges (relative)**, in which colour is set according to the highest absolute value of a computed charge.
* **Charges (absolute)**, in which colour is set by the user, who specifies the range.

The **Highlight charge differences** option enables users to visually identify and compare areas in the molecule with similar charges. Recommended for cartoon models.


The redder the colour, the more negative the charge, and the bluer the colour, the more positive the charge. Atoms that did not converge using the QM partial atomic charge calculation are coloured green. 

## Sequence 

A panel displaying a sequence is at the top of the  Mol* viewer. The panel always displays only the sequence for the selected chain, which can be set using the chain ID. If an atom in a residue or ligand has a warning that the residue or ligand will turn red.

![image](https://github.com/user-attachments/assets/dec28094-eacc-47db-bcf8-fba14ec69683)
Figure 2: Visualisation of the molecule with PDB entry 1uzv. The sequence is displayed at the top of the Mol* viewer.

## Table of residual warnings 

The _Show Residual Warnings_ button allows users to display a table with warnings related to optimization and atomic charge calculations. This table consists of five rows. The columns labelled "Chain ID," "Residue ID," and "Residue Name" indicate the specific location of each issue. There is also a "Warnings" row that provides more detailed information about each problem. Additionally, users can click the Show button next to each warning to focus on the problematic area within the molecule. It is also possible to use the **search** function, which is located above the table, to allow a quick search in the results.

![image](https://github.com/user-attachments/assets/98f8add6-5abd-46a5-a122-2e7589856292)



# Results download

The _Download charges and protonated structure_ button allows the user to download a **ZIP file** containing two files, specifically:

* **mmCIF** file contains coordinates of the protonated structure and partial atomic charges. Details regarding partial charges are provided at the end of the mmCIF file. This section contains information about the calculation methods, atom identification, and the partial atomic charges of the atoms within the molecule. 

```
loop_
_sb_ncbr_partial_atomic_charges_meta.id             # id of the charges 
_sb_ncbr_partial_atomic_charges_meta.type           # type of the charges 
_sb_ncbr_partial_atomic_charges_meta.method         # calculation method name
1 'QM' 'GFN1-xTB/CM5 (with cutoff)'

loop_
_sb_ncbr_partial_atomic_charges.type_id             # id of the charges (pointer to _sb_ncbr_partial_atomic_charges_meta.id)
_sb_ncbr_partial_atomic_charges.atom_id             # atom id (pointer to _atom_site.id)
_sb_ncbr_partial_atomic_charges.charge              # partial atomic charge 
1 1 -0.6462
1 2  0.0888
1 3  0.4992
...
```

* **Json** file containing possible warning messages for individual residues. These warnings alert the user that the structure or calculated partial atomic charges may be incorrect. Details regarding warnings for partial charges calculation are provided in the JSON file. This section includes details about residue identification and warnings encountered during the process.

```
[
    {
        "chain_id": "A",
        "residue_id": 1,
        "residue_name": "ABU",
        "warning": "Atom(s) O were added by PDBFixer. Charge calculation failed for atom(s) O."
    },
    {
        "chain_id": "A",
        "residue_id": 7,
        "residue_name": "ACA",
        "warning": "Atom(s) O were added by PDBFixer. Mapping of formal charges from Dimorphite-DL and CCD to residue failed and therefore the residue is left neutral."
    }
]
```


* **TXT** file contains charges of atoms present in the protonated structure. Individual values are separated by spaces. The charges are ordered by indices of the atoms for which they were computed.

* **PQR** file contains information about the coordinates and charges of the protonated structure. It is similar to PDB, with the two last columns changed to partial atomic charge and atomic radius.

```
ATOM      1  N   MET     1     -23.494 -19.088  -2.588 -0.7600 2.0000
ATOM      2  CA  MET     1     -22.509 -19.864  -3.374 -0.1289 2.0000
ATOM      3  C   MET     1     -21.922 -18.915  -4.401  0.6910 1.7000
ATOM      4  CB  MET     1     -23.176 -21.067  -4.061 -0.4312 2.0000
ATOM      5  O   MET     1     -22.699 -18.157  -4.963 -0.6850 1.4000
```

# Charge calculation process
The calculation of partial atomic charges has five phases:

1) In the first step, the PDBFixer and OpenMM libraries identify and correct structural issues that could degrade the accuracy of partial atomic charge calculations. Specifically, this process involves adding missing heavy atoms to the structure and selecting one position for atoms with multiple alternate positions listed. If the protein structure contains hydrogens, they are removed in this step to ensure consistency in the results.

2) To accurately add hydrogens to hetero-residues, it is necessary first to determine the protonation states of their titratable functional groups. The protonation states are obtained from the Chemical Component Dictionary (CCD) and then supplied by the Dimorphite-DL library. Once we have the information on the protonation states, the Hydride library assigns the hydrogens to the hetero-residues for physiological pH 7.2.

3) Protonation states are determined and hydrogens are added to standard residues using the MoleculeKit library, which is built on the PDB2PQR/PROPKA3 library.mMoleculeKit cannot add hydrogens to hetero-residues. Fortunately, it considers hetero-residues with hydrogens added in the previous step when calculating protonation states. Hydrogens are added for physiological pH 7.2.

4) The added hydrogens are optimised by the GFN-Force-Field. The calculation of the partial atomic charges is sensitive to the quality of the structure, and thus, the optimisation of the hydrogen positions improves the accuracy of the resulting charges. Moreover, hydrogens are added to the structure by two different libraries, and the optimisation unifies how hydrogen is placed. A Cover approach was used to speed up this step, which is described further in the following paragraph.

5) The calculation of partial atomic charges is performed using the semi-empirical quantum mechanical method GFN1-xTB, which, together with the GFN-Force-Field, belongs to the family of extended tight-binding quantum chemistry methods whose theory is derived from density functional theory. These methods are available in the xtb package. The GFN1-xTB method is applicable to all atoms in the periodic table up to radon and can, therefore, be used for variable structures such as those in PDB. The GFN1-xTB method reproduces the PBE0/TZVP/CM5 charges. To overcome the issue of computation complexity, PDBCharges uses the Cover approach, which divides the molecule into smaller regions. Then, the computation is carried out independently for each region. The calculated charges are then provided to the user via the PDBCharges web application.

The computing part has its own [repository](https://github.com/sb-ncbr/PDBCharges).

# Limitations

* The MoleculeKit library is based on the PDB2PQR/PROPKA3 library, which can only handle structures in PDB format. If a structure is not available in this format, users will be notified on the landing page that charge calculations cannot be performed.
* The charges are calculated only for the first model if multiple models are available for a structure (typically structures determined by NMR).
* Several issues may occur during the calculation, such as non-convergence of hydrogen optimization or quantum-mechanical charge calculation. However, due to the Cover approach, these problems are only local, and the results for the rest of the structure remain unaffected. Users are informed of any problems on the results page. Information about the issues is also included in the downloaded partial atomic charge files in JSON format.


# Browser compatibility

| OS      | Version      | Chrome | Firefox | Edge | Safari |
|---------|--------------|--------|---------|------|--------|
| Linux   | Ubuntu 24.04 |   131  |   133   | 131  |  n/a   |
| Windows | Windows 11   |   131  |   133   | 133  |  n/a   |
| MacOS   | Sonoma  14.2 |   130  |   n/a   | n/a  |  17.2  |

# Bug reporting

If you encounter an error or have an idea for an improvement, please send a report to Ondrej Schindler ([ondrej.schindler@mail.muni.cz](mailto:ondrej.schindler@mail.muni.cz)) or open a [GitHub issue](https://github.com/sb-ncbr/PDBCharges_website/issues). Thank you!
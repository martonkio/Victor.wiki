# Working with CIF file.

These are the programs that can be executed on files CIF:
* CIF2Seq
* CIF2secondary
* CIFCorrector
* CIFEditor
* CIFMover
* CIFPDBConverter
* CIFSecondary
* CIFshifter


## CIF2Seq
Converts a CIF file into SEQ (torsion angles) protein structure backbone torsion angles.

Options:
* -i <filename>: Input CIF file
* -o <filename>: Output to file (default stdout)
* -c <id>      : Chain identifier to read
* --all        : All chains
* -m <number>  : Model number to read (NMR only, default is first model)
* --chi        : Write Chi angles (default false)
*-v           : Verbose output
         
If both -c and --all are missing, only the first chain is processed.

Example: CIF2Seq -i home/25C8.cif -o 25C8_seq.txt --all


## CIF2secondary
Converts a CIF file into the Secondary Structur.
The output legend is: H = helix; E = extended (strand, sheet); . = other.

Options:
* -i <filename>: Input file for CIF structure

Example: CIF2secondary -i home/25C8.cif


## CIFCorrector
Adds missing oxygen atoms to protein structure backbones.

Parameter:
* the input filename of the CIF structure to correct

Example: CIFCorrector home/25C8.cif


## CIFEditor
Allows sequential manipulation of protein structure backbone torsion angles.

Parameter:
* the input filename of the CIF structure to edit
* the output filename where store the work

Example: CIFEditor home/25C8.cif home/25C8_edit.cif


## CIFMover
Allows to move all residues in file by fixed offset.

Options:
* -i <filename> : Input CIF file
* -o <filename> : Output CIF file
* [-r <repeat>] : Repeat unit length (default = no rotation)
* [-l <double>] : Angle lambda factor (default = 0.1)
* [-s <number>] : Start residue of fragment (default = first)
* [-e <number>] : End residue of fragment (default = last)

Example: CIFMover -i home/25C8.cif -o home/25C8_mov.cif -s 13


## CIFPDBConverter
Allow to covert a CIF file in PDB format and vice versa. The program accepts in input both CIF and PDB file format.

Options:
* -i <filename> :Input file name
* -o <filename> : Converted file name

Example: 
* CIFPDBConverter -i home/25C8.cif -o home/25C8.pdb
* CIFPDBConverter -i home/25C8.pdb -o home/25C8.cif


## CIFSecondary
Calculate the secondary structure (torsion angles) protein structure backbone torsion angles

Options: 
* -i <filename> : Input CIF file
* -o <filename> :Output to file(the chain letter is appended)
* -c <id>       : Chain identifier to read(default is all chains)
* -m <number>   : Model number to read (NMR only, default is first model)
* -s <1,2,3>    : SS calculation(default 3) => 1 = CIF fields, 2 = torsion angles, 3 = DSSP

                             1,2: H = helix, E = extended(strand,sheet), . = other
                               3: H = alpha-helix, E = sheet, B = bridge, G = 3-10-helix, I = pi-helix, T = n-Turn, S = bend

* --ext         : Extended output (default false). Write the type of aminoacid:

                               N = negative charge, \t P = positive charge
                               h = hydrophilic, \t + = hydrophobic
                               t   , = neutral (hydrophobic)

* -v            \t verbose output\n\n"
            
When parsing multiple chains, one file for each chain is created.

Example: CIFSecondary -i home/25C8.cif -o home/25C8_sec.cif -c A --ext

## CIFshifter
Allows to shift all residues in file by fixed offset.

Options:
* -i <filename>  : Input CIF file
* -o <filename>  : Output CIF file
* [-p <number>]  : Positive *residue* offset
* [-n <number>]  : Negative *residue* offset
* [-P <number>]  : Positive *atom* offset
* [-N <number>]  : Negative *atom* offset
* [--nohydrogen] : Skip hydrogen atoms
* [--renum]      : Reset residue numbering starting from 1

Example: CIFshifter-i home/25C8.cif -o home/25C8_shifted.cif -p 13 --nohydrogen
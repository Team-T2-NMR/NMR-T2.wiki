# Metting Notes for Oct 14th

## Data Sources

- Look up these databases:

    - biomagresbank
    - human metabolome db (partially overlaps with biomagresbank)

- Can get help from Dr. Wishart extracting data

- If one of our data looks strange it's probably an error

- It pays to dive into thedata and learn patterns 


## Modeling

- Tools:

    - Felicity
        
        - Enhanced language for describing atom environment
        - Like SMILE, SMIRK, InChI

    - HOSE

        - Based on pair similarity; can be pretty accurate for getting chemical shifts
        - Algorithm uses features like  electronegativity, size, volume, etc.

    - Find sdf, mol files of structures; freeware programs like jmol, java viewer, mol displayer, chemdraw can view these


- Frequency (i.e. 500 MHz, 600 MHz, etc.) is irrelevant

- Shifts move in certain direction in water. Identify which protons disappear in water (i.e. hydroxyls, aminos, etc.)

- How they map splitting patterns equivalent single peak distance: 4hz is the standard. Every peak are probably same thing if there are 2 or 3 that add up to this (doublets, triplets).

- Look at relation to features and bonding, similarity idea.

- intensity and coupling spectra


## Classifying

- Use the L2 distance to evaluate how close two peaks are


## Computational resources

- Westgrid
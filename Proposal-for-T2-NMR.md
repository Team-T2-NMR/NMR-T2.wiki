
##Title of project?

        Predicting NMR Chemical Shifts from Chemical Structures

##List team members - one per line, in format: [full name], [major] 

        Timothy Goodman - Finance
        Tyler Lazar - Computing Science
        Logan Lin - Computing Science
        Minhui Zhao - Computing Science
        Yu Zuo - Computing Science

## Given EMAIL for each team member, one per line

        Timothy Goodman - tgoodman@ualberta.ca
        Tyler Lazar - tlazar@ualberta.ca
        Logan Lin - lglin@ualberta.ca
        Minhui Zhao - minhui1@ualberta.ca
        Yu Zuo - zuo2@ualberta.ca

##Possible co-coach, who can provide domain knowledge

Dr. David Wishart
(Also listed as potential contacts are Jason Grant and Trent Bjorndahl)

What exactly do you plan to do? (See http://tinyurl.com/Comput651-Proposal)
        
##Final draft

     Given a compound’s chemical structure, we want to predict the proton NMR chemical shifts for all the hydrogen atoms in the compound, assuming water as a solvent. In particular, our goal is to build a generative model of how chemical structures map to proton NMR spectrum chemical shifts, either by building on the methods of existing NMR prediction projects or by building a learner from scratch. As far as we are aware, we will source our data from nmrshiftdb2 (http://nmrshiftdb.nmr.uni-koeln.de/), which contains peer-reviewed examples of structures with their NMR spectra, as well as from the Spectral Database for Organic Compounds (http://sdbs.db.aist.go.jp/sdbs/cgi-bin/direct_frame_top.cgi). Dr. Wishart and his team might provide additional data. None of our group members have much background knowledge about NMR spectra (although Tyler has taken some organic chem courses and knows the basics) so we don’t know the precise structure of the data just yet, but we’ll have a better idea of it once we look into nmrshiftdb2.

     Features we can use in building our learner include the presence and number of different functional groups (such as esters, amides, and hydroxyls), the presence and number of different kinds of bonds (such as CH bonds; CO bonds; and CC single, double and triple bonds), bond angles, molecular weight and volume, distances between atoms, and other factors that contribute to a proton’s chemical environment. For example, if our system were to predict cyclohexane correctly, it would take (say) the number of carbon atoms, the probability distribution of their possible spatial arrangements (i.e. the axial and equatorial chair conformations), and the bond angles in each conformation, among other things, and produce a spectrum with a single peak at a chemical shift of 1.42 ppm. We understand that some of these features, such as inter-atom distances, will not be available or feasible to obtain for many structures. As for information used by our learner, it will initially have all the data that it needs in the form of structure-spectrum gold-standard pairings. In addition, we can explicitly code into the learner any a priori domain knowledge it might need. No simulations should be necessary.

      Our project is empirical and will require domain-specific functionality to wrap the learner. We expect primarily to use nmrshiftdb2-associated software as well as tools to work with chemical structures and graph NMR spectra. Dr. Wishart and his team can provide guidance in this area.
    Naturally, we plan to evaluate our system on a set of gold-standard structure-spectrum data, likely from the same source where we obtain our training data. To help place our results into a larger context, we also plan to compare our system’s performance with that of nmrshiftdb2’s predictor, which is among the state-of-the-art computational approaches to this task, and possibly with trained human prediction, which is the standard approach.

    The following papers may be of interest in the course of this project:

-**“Building blocks for automated elucidation of metabolites: Machine learning     methods for NMR prediction”:** (http://www.biomedcentral.com/1471-2105/9/400/)

-**“Structure-Based Predictions of 1H NMR Chemical Shifts Using Feed-Forward Neural Networks”:**(http://pubs.acs.org/doi/abs/10.1021/ci034228s)

-**“Diterpene Structure Elucidation from 13C NMR-Spectra with Machine Learning”:** (http://link.springer.com/chapter/10.1007/978-1-4615-6059-3_12)

-**Additional papers as needed through:** http://www.journals.elsevier.com/progress-in-nuclear-magnetic-resonance-spectroscopy/most-cited-articles/ and Google Scholar



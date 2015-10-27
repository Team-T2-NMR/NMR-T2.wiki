There are required fields in this form marked :
Title of project?

        Predicting NMR Chemical Shifts from Chemical Structures

List team members - one per line, in format: [full name], [major] 

        Timothy Goodman - Finance
        Tyler Lazar - Computing Science
        Logan Lin - Computing Science
        Minhui Zhao - Computing Science
        Yu Zuo - Computing Science

Given EMAIL for each team member, one per line

Timothy Goodman - tgoodman@ualberta.ca
Tyler Lazar - tlazar@ualberta.ca
Logan Lin - lglin@ualberta.ca
Minhui Zhao - minhui1@ualberta.ca
Yu Zuo - zuo2@ualberta.ca

Possible co-coach, who can provide domain knowledge

Dr. David Wishart
(Also listed as potential contacts are Jason Grant and Trent Bjorndahl)

What exactly do you plan to do? (See http://tinyurl.com/Comput651-Proposal)
        
Planning

Papers you plan to read/critique
See part 7
If Empirical study:
  1. Code you plan to write (or download)
  2. Experiments you plan to perform
We will download the nmrshiftdb2 database and its associated software.
We will compare the accuracy of our generative model to the nmrshiftdb2 predictor and possibly also the conventional method, which is based on a general set of rules and human judgement.

If theoretical analysis
  1.Theorems you plan to explore
  2. Discuss relevance to ML [466/551] or PGMs [659]


N/A
Describe the task, at a high level -- I/O and objective.
   *Eg, is it LEARNING?  If so,
what is the performance task (input, and output)
what type of training data [If PGM: do you know the structure?  Or have priors over the structures, or parameters? ]  
Is the goal …
a good model of the world (ie, a generative objective), or    
is it a good discriminative system (a classifier)?
Or is it REFINING an approximate model?  Or adding in new variables?    
   *Or is it hand-coding a network, based on prior knowledge?              
   *If so, what is source of that knowledge?
   *In any case, how will you evaluate the resulting system?
(If your task is none of the above, be sure to give a similarly precise specification of the system --  
eg, its desired I/O, and objectives)


Performance task: Given a compound’s chemical structure, we want to predict the proton NMR chemical shifts for all the hydrogen atoms in the compound, assuming water as a solvent.
Data: As far as we are aware, we will source our data from nmrshiftdb2 (http://nmrshiftdb.nmr.uni-koeln.de/), which contains peer-reviewed examples of structures with their NMR spectra, as well as from the Spectral Database for Organic Compounds (http://sdbs.db.aist.go.jp/sdbs/cgi-bin/direct_frame_top.cgi). Dr. Wishart and his team might be able to provide additional data. None of our group members have much background knowledge about NMR spectra (although Tyler has taken some organic chem courses and knows the basics) so we don’t know the precise structure of the data just yet, but we’ll have a better idea of it once we look into nmrshiftdb2.
Goal: Our goal is to build a generative model of how chemical structures map to proton NMR spectrum chemical shifts in the form of a good predictor, either by building on the methods of existing NMR prediction projects or by designing a model and learner from scratch.

Specify the "objects" / "features" involved -- ie, what are the "nodes" for the PGM?
   Eg, disease state (of patient), interpretation (of pixels), (expression of) genes, (role of) words,


Possible features include: the presence and number of different functional groups (such as esters, amides, and hydroxyls), the presence and number of different kinds of bonds (such as CH bonds; CO bonds; and CC single, double and triple bonds), bond angles, molecular weight and volume, distances between atoms and other factors that contribute to a proton’s chemical environment. We understand that some of these features, such as inter-atom distances, will not be available or feasible to obtain for many structures.
If empirical: describe the status of the data / required information:
Does your learner initially have all of the "information" (data, prior knowledge, graph structures, ...) needed?
Or do you have to obtain some of it?
Or can the system user get this information, perhaps from a simulator?

Our learner will initially have all the data that it needs in the form of structure-spectrum gold-standard pairings. In addition, we can explicitly code into the learner any a priori domain knowledge it might need. No simulations should be necessary.





Final Draft

Given a compound’s chemical structure, we want to predict the proton NMR chemical shifts for all the hydrogen atoms in the compound, assuming water as a solvent. In particular, our goal is to build a generative model of how chemical structures map to proton NMR spectrum chemical shifts, either by building on the methods of existing NMR prediction projects or by building a learner from scratch. As far as we are aware, we will source our data from nmrshiftdb2 (http://nmrshiftdb.nmr.uni-koeln.de/), which contains peer-reviewed examples of structures with their NMR spectra, as well as from the Spectral Database for Organic Compounds (http://sdbs.db.aist.go.jp/sdbs/cgi-bin/direct_frame_top.cgi). Dr. Wishart and his team might provide additional data. None of our group members have much background knowledge about NMR spectra (although Tyler has taken some organic chem courses and knows the basics) so we don’t know the precise structure of the data just yet, but we’ll have a better idea of it once we look into nmrshiftdb2.
Features we can use in building our learner include the presence and number of different functional groups (such as esters, amides, and hydroxyls), the presence and number of different kinds of bonds (such as CH bonds; CO bonds; and CC single, double and triple bonds), bond angles, molecular weight and volume, distances between atoms, and other factors that contribute to a proton’s chemical environment. For example, if our system were to predict cyclohexane correctly, it would take (say) the number of carbon atoms, the probability distribution of their possible spatial arrangements (i.e. the axial and equatorial chair conformations), and the bond angles in each conformation, among other things, and produce a spectrum with a single peak at a chemical shift of 1.42 ppm. We understand that some of these features, such as inter-atom distances, will not be available or feasible to obtain for many structures. As for information used by our learner, it will initially have all the data that it needs in the form of structure-spectrum gold-standard pairings. In addition, we can explicitly code into the learner any a priori domain knowledge it might need. No simulations should be necessary.
Our project is empirical and will require domain-specific functionality to wrap the learner. We expect primarily to use nmrshiftdb2-associated software as well as tools to work with chemical structures and graph NMR spectra. Dr. Wishart and his team can provide guidance in this area.
    Naturally, we plan to evaluate our system on a set of gold-standard structure-spectrum data, likely from the same source where we obtain our training data. To help place our results into a larger context, we also plan to compare our system’s performance with that of nmrshiftdb2’s predictor, which is among the state-of-the-art computational approaches to this task, and possibly with trained human prediction, which is the standard approach.
    The following papers may be of interest in the course of this project:

“Building blocks for automated elucidation of metabolites: Machine learning     methods for NMR prediction” (http://www.biomedcentral.com/1471-2105/9/400/)
“Structure-Based Predictions of 1H NMR Chemical Shifts Using Feed-Forward Neural Networks” (http://pubs.acs.org/doi/abs/10.1021/ci034228s)
“Diterpene Structure Elucidation from 13C NMR-Spectra with Machine Learning” (http://link.springer.com/chapter/10.1007/978-1-4615-6059-3_12)
Additional papers as needed through http://www.journals.elsevier.com/progress-in-nuclear-magnetic-resonance-spectroscopy/most-cited-articles/ and Google Scholar
        

Specify the type of analysis (can be >1 type).

Empirical  
Supervised learning

     7.    Specify some of the papers you plan to read / understand.
                   
“Building blocks for automated elucidation of metabolites: Machine learning     methods for NMR prediction” (http://www.biomedcentral.com/1471-2105/9/400/)
“Structure-Based Predictions of 1H NMR Chemical Shifts Using Feed-Forward Neural Networks” (http://pubs.acs.org/doi/abs/10.1021/ci034228s)
“Diterpene Structure Elucidation from 13C NMR-Spectra with Machine Learning” (http://link.springer.com/chapter/10.1007/978-1-4615-6059-3_12)
Additional papers as needed through http://www.journals.elsevier.com/progress-in-nuclear-magnetic-resonance-spectroscopy/most-cited-articles/ and Google Scholar

     8.    Would your group be willing to meet over reading week?

    Yes.

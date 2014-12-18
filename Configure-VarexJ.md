JPF options:

It is required to disable path search (e.g., BFS)! Set search class:  
search.class=.search.RandomSearch

Variability-Aware options:

# set feature expression [SAT, BDD]
factory=BDD

# set choice type [TreeChoice, MapChoice]
choice=TreeChoice

# define constraints of the application with a dimacs file can be created with FeatureIDE (http://fosd.net/fide):
featuremodel="path"\model.dimacs 

# set method frame [StackHandler] (currently only one type supported)
--
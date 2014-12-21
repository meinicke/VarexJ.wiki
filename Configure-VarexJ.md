### JPF options:

It is required to disable path search (e.g., BFS)!

Set search class: _search.class=.search.RandomSearch_

### Variability-Aware options:

set feature expression [SAT, BDD]:
_factory=BDD_

set choice type [TreeChoice, MapChoice]:
_choice=TreeChoice_

define constraints of the application with a dimacs file, can be created with FeatureIDE (http://fosd.net/fide):
_featuremodel="path"\model.dimacs_

set method frame \[StackHandler\] (currently only one type supported)
## Assign weightage for the stated objectives:


|Objectives|Weightage|
|---|---|
|User friendly|5|
|Portable|4|
|Quality of paper|5|
|Automatic|8|
|Cost|3|


## PUGH Chart:


|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|---|---|---|---|---|---|
|User friendly|5|++|+|Datum|-|
|Portable|4|+|-|Datum|-|
|Quality of paper|5|-|-|Datum|-|
|Cost|3|++|+|Datum|--|
|Automatic|8|+|+|Datum|+|
|+ score||28|16|0|8|
|- score||5|-9|0|-20|
|Total||23|7|0|-12|

## Justification:

|Design Idea No.|Objective|Score given|Justification|
|---|---|---|---|
|1|User friendly|++|It is very user friendly becuase it does not contain any complexcity.|
||Portable|+|As it is 3/2 ft machine so it can be portable.|
||Quality of paper|-||
||Cost|++||
||Automatic|+||
|2|User friendly|+||
||Portable|-||
||Quality of paper|-||
||Cost|+||
||Automatic|+||
|3|User friendly|0||
||Portable|0||
||Quality of paper|0||
||Cost|0||
||Automatic|0||
|4|User friendly|-||
||Portable|-||
||Quality of paper|-||
||Cost|--||
||Automatic|+||

# Clustering of sub-function and functions into glass box/function tree.
![](https://github.com/D-Division-2019-2020-Odd/Repo-12/blob/master/subsystems%20of%20function%20tree.png)

# Identified list of sub-functions :
|SL.NO.|SUB-FUNCTION NAMES|
|----|----|
|1|Fold paper|
|2|Glue paper|
|3|Transport paper|
|4|Process completion|

# System interaction details table (for all the systems) :
## Interaction details :-
### Material interactions:- Solids,liquids and gases that flows from one sub-system to the next.

### Energy interactions :- Energies that must be transmitted or shielded between sub-systems.

### Data interactions :- Signals(electrical/visual) that must be processed from one sub-system to the next.

### Spacial interactions :- Geometrical dimensions,degrees of freedom,tolerants and constraints that must be maintained between the the sub-systems.

Fold paper:

|Interactions|Glue paper|Transport paper|Process completion|
|---|---|---|---|
|Energy interaction|Yes|Yes|Yes|
|Data interaction|no|no|no|
|Material interaction|yes|yes|yes|
|Spatial interaction|yes|yes|yes|

   There is a energy interaction between fold of paper and notification since there is a transmission of power.The given input is paper and the output is given in the form of paper bag.To fold the paper electrical energy is converted into mechanical energy.There is a material interaction between the fold of paper,gluing of paper,transport of paper and process completion. The size of the paper is adjusted and is transported again to fold.All the sub systems are spatially interconnected.


Glue paper:


|Interactions|Fold paper|Transport paper|Process completion|
|---|---|---|---|
|Energy interaction|Yes|Yes|Yes|
|Data interaction|no|no|no|
|Material interaction|yes|yes|yes|
|Spatial interaction|yes|yes|yes|


   There is a energy interaction between glue of paper and transport of paper, since there is a transmission of power.Gluing of paper is done in a such a way that the glue is applied to only a certain part of the paper where it is necessary.There is a material interaction between the fold of paper,gluing of paper,transport of paper and process completion. Then size of the paper is adjusted and is transported again to fold.All the sub systems are spatially interconnected.


Transport of paper:


|Interactions|Fold paper|Glue paper|Process completion|
|---|---|---|---|
|Energy interaction|Yes|Yes|Yes|
|Data interaction|no|no|no|
|Material interaction|yes|yes|yes|
|Spatial interaction|yes|yes|yes|


There is a energy interaction between transport of paper and process completion, since there is a transmission of power.Transport of folded paper is done in a such a way that paper is collected at the end with some notification.There is again a material interaction between the fold of paper,gluing of paper,transport of paper and process completion.All the sub systems are spatially interconnected.


Process completion:


|Interactions|Fold paper|Glue paper|Transport paper|
|---|---|---|---|
|Energy interaction|no|no|Yes|
|Data interaction|no|no|no|
|Material interaction|no|no|yes|
|Spatial interaction|no|no|no|

There is a no energy interaction between fold of paper and process completion, since there is a no reverse transmission of power.Transport of folded paper is done in a such a way that paper is collected at the end with some notification which does not happen in reverse .There is no any  material interaction between process completion and the fold of paper,gluing of paper,transport of paper .All the sub systems in this  are not spatially interconnected.































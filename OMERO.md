### Types de données images sur le serveur OMERO 
    
1. *images de références communes au labo*
- usage: partager (en interne) des images de références "publiques"
- créer un groupe pour le labo qui contient toutes les images de référence, en mode read only
- nommer quelques administrateurs à ce groupe (group owner)
- cela permet:
     * les administrateurs OMERO ont tous les droits sur les fichiers (read/write/annotate/delete/move/etc..)
     * les owners ont le droit de faire read/write/annotate/delete mais pas move
     * les autres ont le droit "read" only.
            
2. *images de références communes à une équipe*:
- usage: partager des images de références ayant des contraintes de diffusion (ex: soumises à NDA)
- créer un groupe pour les personnes travaillant sur ces images (en mode read+annotate)
- nommer des administrateurs de ce groupe
- cela permet un usage read+annotate, pour un nombre restreint de personnes
    
3. *images privées*;
- usage: stocker ses propres résultats, sans les partager
- créer un groupe "private" pour chaque utilisateur de omero, le définir en groupe par défaut
- cela permet de stocker/annoter/détruire ses propres images sans se préoccuper des nommages et sans "polluer" les dépots communs
- à tout moment, si ces images acquièrent un statut de référence, on peut les déplacer dans un dépot commun. Lors de ce déplacement, les tags devraient être conservés. Attention, ce déplacement ne sera possible que si l'utilisateur a droit d'écriture sur le groupe de destination (en être administrateur ou propriétaire)
         
4. *utilisation des notions de projets et dataset*
- règle: un projet contient un ou des datasets
- voir à l'usage si il est nécessaire de nomenclaturer cela ou si chacun organise ses espaces comme il l'entend
       
QUID d'un accés publique (publication)? => créér un profile 'public.user' et un groupe 'public data' ?
  
### Principe de mise à disposition des données: 
      
Partage de données: http://help.openmicroscopy.org/sharing-data.html

* l'idée est de mettre une donnée D dans un groupe correspondant à un projet P1 sur lequel X travaille (et dans lequel la donnée a été acquise)

* Si un utilisateur X produit une donnée D, il ne peux mettre cette donnée que dans UN SEUL groupe (auquel il appartient; il n'existe pas de liens intergroupes).
* Quelque soit le groupe dans lequel la donnée D est partagée, le "data owner" à tous les droits (r+w) sur ses images, et il est également le seul (hormis AdminSys) à pouvoir déplacer (move) ses données d'un groupe à un autre! 

Selon les droits défini pour un groupe donné:
- Read Only (r): les membres du groupe peuvent UNIQUEMENT voir/accéder à la donnée;
- Read-Annotate (r+a): les membres du groupe peuvent voir/accéder à la donnée ET l'annoter;
- Read-Write (r+w): les membres du groupe peuvent TOUT faire (y compris supprimer la donnée).
Les "group owners" peuvent voir, annoter, éditer et supprimer les données d'autres membres du groupe!

Si X veut utiliser sa donnée D dans un projet P1, alors il créée un groupe pour P1 (qu'il peut appeler P1 ;-), avec un acces en read-only (r). Puis il "importe" D dans le groupe P1 dans Omero.
- Les membre du groupe P1 auront accès à D en r
- Les owners du groupe P1 auront accès à D en r+a

Si un owner de P1 veux rajouter quelqu'un dans le projet qui voit les données en r alors il le rajoute en tant que group member. 

Si un owner de P1 veux rajouter quelqu'un dans le projet qui voit les données en r+a alors il le rajoute en tant que group owner.

Si l'administrateur veux rajouter quelqu'un dans le projet qui voit les données en r+w alors il le rajoute en tant qu'administrateur de la BDD Omero !!

Maintenant, si Y veux utiliser cette donnée D dans un autre projet P2 différent de P1, il est nécessaire de dupliquer la donnée dans P2 (cad l'importer une deuxième fois dans Omero) comme si c'était deux objets différents. Chacune des données vivra sa vie dans son projet respectif.
      
Outres ses membres, propriétaires et administrateur, un groupe peut contenir 2 types d'objets:
- Les datasets qui servent à regrouper dans des ensembles de données (par exemple une séquence d'image, ou une image et ses segmentations). A priori l'intéret est de "regrouper" les choses, et de pouvoir faire certaines opérations comme un "move" (autres?) en un bloc.
- Une image est nécessairement contenue dans un dataset (même si elle est seule).
- les projets (au sens objet Omero), qui permettent d'organiser les données en sous-projets.
      
#### Règle mnémothechnique: Un administrateur gère des gens dans un groupe, un owner gère des données


### POINTS À DÉVELOPPER:
- l'action 'move' d'un groupe à un autre entraine la perte des tags (mais pas des autres annotations!).
- il semble que le problème viennent de la définition 'locale' des tags: différents pour chaque groupe !!
- possibilité de créer automatiquement les tags manquants?
- l'action 'paste' (image link) d'un groupe à l'autre ne fonctionne pas (encore?) !
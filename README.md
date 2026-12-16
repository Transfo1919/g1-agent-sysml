# Agent G1 i-intérim : diagramme SysML interactif

Carte complète de l'agent vocal du robot d'accueil Unitree G1 de l'agence i-intérim :
matériel, logiciels, flux et outils, en une page web.

Lié au dépôt de l'agent : [fanok7/g1-agent-CDG](https://github.com/fanok7/g1-agent-CDG).

Contributeur : [Fanok7](https://github.com/fanok7)

<p align="center">
  <img src="docs/robot_visage.jpg" alt="Le robot G1 avec son visage à écrans OLED et la caméra UGREEN" width="300">
  &nbsp;&nbsp;
  <img src="docs/robot_tete_webcam.jpg" alt="La tête du G1, la caméra UGREEN et la bouche OLED" width="300">
</p>

## Ouvrir la page

**https://transfo1919.github.io/g1-agent-sysml/**

La page est **protégée par un mot de passe** : demandez-le à l'équipe du projet.
Le contenu est chiffré (AES-GCM, clé dérivée du mot de passe par PBKDF2-SHA256, 600 000 tours) ;
il n'est déchiffré que dans votre navigateur, après saisie du bon mot de passe.

Cinq vues : Structure (bdd), Câblage (graphe de nœuds), Flux (ibd), Agent en détail (ibd), Outils (bdd).
Un clic sur un bloc ouvre sa fiche : rôle, machine où il tourne, fichiers, ce qu'il reçoit et ce qu'il envoie.

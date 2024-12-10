Résultats d'implémentation:
Dans notre projet, nous avons a ce jour implémenté une partie conséquente de la logique de notre jeu
Notre jeu se basant sur la distance parcourue par l'utilisateur, nous avons implémenté un podomètre interne pour calculer le trajet effectué par le joueur.
Nous avons par ailleurs toute la logique de notre jeu de créée : 
- un menu d'exploration qui nous montre les créatures que nous pouvons rencontrer si on effectue la distance demandée, distancée calculée à partir d'une séquence de fibonnaci avec un peu de randomisation des valeurs. Ces creatures ont également differentes probabilités d'apparaitre selon leur niveau de rareté, avec en bonus au bout de 10km (distance à parcourir par jour recommandée par le medical) une créature légendaire.
- un menu de statistiques du joueur qui sauvegarde certaines données potentiellement intéressantes pour le joueur : nous avons d'ailleurs pu en rajouter grâce aux suggestions des tests
- un menu de collection qui permet de voir l'ensemble des créatures que l'on a pu capturer durant l'utilisation de l'application avec plus d'une trentaine de créatures différentes disponibles, aux images low poly drôles 
- un menu d'équipe permettant la sélection des créatures à utiliser lors de combats contre l'IA (point suivant) et permettant de voir dans quelle condition ils sont
- une pop-up de combat qui s'active lorsqu'on clique sur une créature dépassée, et un combat simple pour la capturer, avec des dégats calculés sur l'ennemi, mais également sur les créatures alliées
- une fonction de régénération des créatures via la distance parcourue

Les potentielles voies d'amélioration : 
- Nous n'avons pas encore réussi à implémenter la sauvegarde de la liste de créatures à affronter, ce qui est un problème si on ferme l'application.
- Nous aimerions également ajouter un principe de changement de "biome" pour rendre le jeu un peu plus interactif : apres une certaine distance parcourue, le joueur atteint une nouvelle zone et peut dès lors obtenir des créatures qu'il ne pouvait pas auparavant. Nous n'avons pas ajouté cela pour l'instant car la quantité de créatures pour que cela soit pertinent était trop importante, mais nous pensons qu'il pourrait être relativement aisé de l'ajouter dans le futur.
- Nous avons créé un menu paramètres qui pour l'instant ne donne aucune option : nous pourrions envisager des options comme une musique ou des vibrations lorsqu'on rencontre une nouvelle créature
- Nous pourrions potentiellement ajouter une animation de marche comme ce que nous avions imaginé au tout début. Cette idée a été rapidement remise à plus tard au vu de sa complexité, mais nous pourrions imaginer avoir une animation sur le menu d'exploration montrant la personne se déplacer.
 

Retours sur les tests d'utilisabilités

Au travers de nos tests d'utilisabilités, nous avons retenu que l'équilibrage était une part très importante de notre gameplay. Comme lors de ceux-ci, nous avions du boosté artificiellement nos équipes pour permettre aux testeurs de jouer, nous avons pu imaginer les difficultés relatives à mettre en place et c'est ce que nous avons fait.

![Courbe Difficulté](https://github.com/user-attachments/assets/4bebaf40-7799-474a-974e-c91fa4835fe2)

Nous avons pu aussi voir que les combats n'étaient pas aussi compréhensibles que nous le pensions, nous avons essayé d'y ajouter des indications pour faciliter cette compréhensions.
![Logique Combat](https://github.com/user-attachments/assets/22cfab15-fcff-47fc-b431-6984aa0e7e0b)
Nous avions demandé si en termes d'ergonomie, un swipe entre les pages pourrait être intéressant. Au vu des résultats de notre questionnaire, nous n'avons pas trouvé cela urgent, et nous avons remis à plus tard cette fonctionnalité
![Ergonomie d'utilisation](https://github.com/user-attachments/assets/da7b032d-0e26-4d3a-9c60-c5df94cb90cb)
![Swipe Menu](https://github.com/user-attachments/assets/4ace1384-e579-472b-830d-446b0e54d4b9)



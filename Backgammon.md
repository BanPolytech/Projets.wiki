<h1>Backgammon</h1>
<h2>Règles</h2>

<p>Dans une première partie dite, d’initialisation, on implémente d’abord l’échiquier avec les pions</p>
<p>Dans la suite logique des choses, le programme va entrer dans une instance qui ne se finira que lorsque le joueur ou l’IA gagne. On peut ainsi définir des “règles” qui vont établir le déroulement des différentes étapes de jeu.</p>
<p>La première étape a pour but l’avancement de tous les pions du joueur jusque dans le jan intérieur (les 6 dernières cases). Pour ce faire le joueur doit se plier à certaines règles></p>
<p>Parmi lesquelles :</p>
<ul>
<li>Un pion peut être déplacée vers une case vide ou une case contenant un seul pion adverse, dans ce cas il est “mangé” et posé au milieu de l’échiquier</li>
	<li>Quand un pion a été “mangé” il ne peut rentrer que dans les 6 premières cases du joueur, en fonction donc des dés</li>
	<li>Un joueur ne peut effectuer aucun autre mouvement tant qu’un de ses pions est sorti</li>
	<li>Si on ne peut jouer un mouvement, il est dit “perdu”</li>
	<li>A la différence des dames classiques, le saut se fait sans prise, les pions restent en jeu pendant toute la partie</li>
</ul>

<p>La seconde étape intervient lorsque tous les pions sont dans le jan intérieur, le joueur doit, pour gagner, sortir ses pions. Pour ce faire, il doit obéir à d’autres règles.</p>

<p>Parmi lesquelles :</p>
<ul>
<li>Si le joueur possède une dame sur la case indiquée par le dé il peut soit :</li>
<ul>
<li>Sortir une dame de cette case</li>
<li>Effectuer un déplacement d’un pion situé sur une case plus élevée</li>
</ul>
<li>Si le joueur ne possède pas de dame sur la case indiquée par le dé :</li>
<ul>
	<li>Il possède un ou des pions sur une case plus élevée : Il doit jouer un de ces pions en l’avançant</li>
	<li>Il ne possède plus de dames sur aucune des cases plus élevées : il doit sortir une dame de la case la plus élevée qu’il occupe</li>
</ul>
</ul>

<p>Ainsi, d’un point de vue syntaxique, nous allons pouvoir nous référencer à ces règles pour pouvoir implémenter correctement toutes les mécaniques élémentaires du jeu.</p>




<h2>Structure globale du programme</h2>
<ul>
<li>On initialise la partie en remplissant la matrice modélisant l’échiquier</li>
<li>La partie est lancée, tant qu'aucun joueur n'a pas sorti tous ses pions du tablier:</li>
<ul>
	<li>L’utilisateur choisit le premier pion qu’il va bouger</li>
<li>On affiche tous les coups possibles de l’utilisateur avec ce pion</li>
<li>L’utilisateur choisit son coup</li>
<li>On applique le coup aux structures de données</li>
<li>On affiche l’échiquier.</li>
<li>Si l’utilisateur n’a pas gagné, alors l’IA joue: on lance la fonction backtrack</li>
<li>On affiche l’échiquier.</li>
</ul>
</ul>

<p align="center">
  <b>First Issue: How to model the Backgammon's elements?</b><br>
  <br><br>
</p>

In other words: Wich data structure should we choose?

<p align="center">
<img src="http://mathias.hadji.etu.perso.luminy.univ-amu.fr/image-echequier.png">
<br>
</p>

In Backgammon, the board contain 24 triangles called "points" and a ridge called "bar" which contain the hit checkers.
Therefore, the board is modelled by a two-dimensional array: T[ i ][ j ]

i : include &isin;

There is a Chessboard :

an array : T[x][y]


x : x= 26, Number of pawns

y : y= 2, The number of the player (0 for White, 1 for Black)

There are White and Black checkers (or pawns) :

BLACK : o

RED : x

<h1>BACKGAMMON</h1>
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

<h2>Intelligence Artificielle</h2>

<h1>Fonction backtrack</h1>

L’intelligence artificielle agit à travers la fonction backtrack, cette fonction suit l'algorithme min-max qui est basé sur les arbres.

<p align="center">
<img src="http://mathias.hadji.etu.perso.luminy.univ-amu.fr/image_arbre_backtrack.png">
<br>
</p>
 
L'algorithme est récursif, il a pour paramètre la profondeur de la branche de l’arbre à laquelle on se trouve. L’algorithme évalue tous les coups possibles pour l’IA et toutes les réponses possibles du joueur jusqu’à une certaine profondeur: un nombre maximal de coups fixé selon la difficulté du jeu. 
À chaque feuille de l’arbre, une fonction évalue l'échiquier afin de savoir à quel point le coup sera favorable à l’IA. 
À chaque branche, si c’est le tour de l’IA, on garde la plus grande valeur évaluée et si c’est le tour du joueur, on garde la plus petite valeur évaluée car on est part du principe que le joueur joue le coup le plus favorable pour lui (et donc défavorable pour l’IA).

Voici notre algorithme min-max:

`
<p>
Fonction backtrack( prof )<br><br>
{<br><br>
C ←  coups possibles<br><br>
tmp ← +∞ ou -∞<br><br>
Si (prof < prof_max)   //si on se trouve sur une branche<br><br>
Alors:<br><br>
{<br><br>
	pour c ∈ C   //pour chaque coup c possible<br><br>
	{<br><br>
	Jouer c<br><br>
	v ← backtrack(prof + 1)<br><br>
tmp ← min(tmp, v) OU max(tmp, v)<br><br>
Annuler c<br><br>
Retourner tmp <br><br>
}<br><br>
Retourner tmp<br><br>
}<br><br>
Sinon   //si on se trouve sur une feuille<br><br>
{<br><br>
v ← évalutation de l’échiquier<br><br>
Retourner v<br><br>
}<br><br>
}<br><br>
</p>
`

<h1> Optimisation de l'algorithme: la coupure Alpha-Bêta</h1>

L’algorithme min-max fait calculer à l’ordinateur la totalité des coups possibles, or, dans certains cas, le parcours de toutes les branches d’un arbre est inutile:

C’est pourquoi l’algorithme min-max est optimisé avec la coupure alpha-voici, alpha et bêta étants respectivement initialisés à -∞ et +∞, voici le nouvel algorithme:

```
fonction ALPHABETA(P, alpha, beta) /* alpha est toujours inférieur à beta */<br><br>
{<br><br>
Si (P est une feuille), Alors: <br><br>
{<br><br>
retourner la valeur de P<br><br>
}<br><br>
Sinon<br><br>
{<br><br>
Si (P est un nœud Min)<br><br>
Alors<br><br>
{<br><br>
            	Val = ∞<br><br>
            	Pour tout enfant Pi de P, faire:<br><br>
{<br><br>
            	Val = Min(Val, ALPHABETA(Pi, alpha, beta))   <br><br>             
               	si alpha ≥ Val alors  /* coupure alpha */<br><br>
                   	{<br><br>
		retourner Val<br><br>
               	}finsi    <br><br>
               	beta = Min(beta, Val)<br><br>
           }Fin pour        <br><br>   
Sinon<br><br>
{<br><br>
Val = -∞<br><br>
Pour tout enfant Pi de P, faire:<br><br>
	{<br><br>
		Val = Max(Val, ALPHABETA(Pi, alpha, beta)) <br><br>               
		Si (Val ≥ beta) Alors:  /* coupure beta */<br><br>
		{<br><br>
retourner Val<br><br>
}FinSi   <br><br>
alpha = Max(alpha, Val)<br><br>
}FinPour<br><br>
}Finsi<br><br>
Retourner Val<br><br>
}FinSi<br><br>
}<br><br>
```

<h2>Implémentation</h2>

<h3>Structures de données</h3>

Eeet oui !!!!
La putain de sa m regarde ce que ca fait
Essaye en faisant comme au debut genre br c’est niqué
Faut faire
<br><br> jcrois ou qu’un seul
A voir

Il manque les indentations
Je vais tester avec <p>

Att
Psk regarde dans le truc de vectorisation comment c’est bien fait il doit y avoir une balise ou quoi

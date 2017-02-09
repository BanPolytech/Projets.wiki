<h1>Implémentation</h1>

<h2>Structures de données</h2>

L’échiquier est modélisé par un tableau d’entiers: 
```C
int T[ 25 ];
```
Chaque case de l’échiquier est modélisée par T[i] avec:
<ul>
	<li>i ∈ [|1,24|] :  c’est le numéro de case (voir image de l’échiquier plus haut) </li>
<li>T[i] ∈ [|-15,15|]: il correspond au nombre de pions présents sur cette case</li>
<ul>
	<li>T[i] ∈ [|-15,-1|] si c'est l'utilisateur qui a des pions sur cette case</li>
	<li>T[i] = 0 si aucun pion n'est présent sur cette case</li>
	<li>T[i] ∈ [|1,15|] si c'est l'IA qui a des pions sur cette case</li>
</ul>
</ul>

Nous avons besoin de 4 autres variables pour modéliser correctement le tableau, ce sont pointeurs sur des compteurs entiers:
<ul>
	<li>Cimetiere_IA et Cimetiere_U comptent le nombre de pions morts</li>
	<li>Sortie_IA et Sortie_U comptent le nombre de pions sorties de l’échiquier</li>
</ul>

```C
int *Cimetiere_IA;
int *Cimetiere_U;
int *Sortie_IA;
int *Sortie_U;
```
La fonction backtrack nécessite également une structure de donnée représentant les coups possibles, nous avons choisi d'utiliser la structure ci-dessous et de la modéliser ensuite sous la forme d'un tableau. On aura donc un tableau de struct coup, autrement dit, un tableau de coups.

```C
typedef struct coup
{
	int joueur;
	int depart;
	int deplacement;
}coup, *tpc;

coup coups[n];
```

<h2>Modules</h2>
<p>On envisage dans un premier temps le découpage modulaire suivant :</p>
<ul>
<li>Module <b>Initialisation</b> qui va initialiser l’interface graphique ainsi que les structures de données</li>
	<li>Module <b>Gameplay</b> qui va regrouper toutes les mécaniques du jeu traduites à partir des règles</li>
	<li>Module <b>Interface</b> qui va modéliser l'échiquier et indiquer visuellement les coups que le joueur peut effectuer</li>
</ul>
	<li>Module <b>IA</b> qui va faire vivre l’ordinateur en lui permettant de jouer de la meilleur des manières</li>
	<li>Module principal qui gérera les échanges entre le programme et son utilisateur</li>
</ul>

<h2>Fonctions</h2>

<p><b>coups_possibles(prof)</b>: cette fonction retourne une liste composée de tous les coups possibles.</p>
<p>Son paramètre <b>prof</b> est la profondeur de l'arbre de backtrack à laquelle on se trouve, prof%2 sera donc égale au numéro du joueur pour lequel on va anticiper les coups: 0 pour l'IA et 1 pour l'utilisateur</p>
<p>Voici la structure de cette fonction:</p>
<p>Pour chaque case de l'échiquier:</p>
<p>Si le joueur en question possède des pions sur la case, Alors:</p>
<ul>
     <li>Pour chaque somme de combinaison de dés possibles:</li>
     <ul>
         <li>Si il est possible de placer une dame à la case correspondante, Alors ajouter le coup correspondant au tableau de coups</li>
     </ul>
</ul>

<p><b>evaluation()</b>: cette fonction retourne un indice qui communiquera un "score" servant à déterminer l'avance de l'IA dans la partie.</p>
<p>Ele n'a pas de paramètre car elle effectue la même action quelque soit </p>
<p>Cette valeur sera calculée en fonction de la position des pions du joueur. Plus les pions sont proches du jan intérieur du joueur, plus le score augmente. L'attribution des points par rapport aux cases se fera de telle manière :</p>
<img src="http://esteban.gobert.etu.perso.luminy.univ-amu.fr/backgammon_score.jpg">
<p>Dans le cas de l'image, on voit que le score du joueur Noir est de : 2x1 + 5x2 + 3x4 + 5x8 = 64</p>
<p>On a décidé de calculer le score de cette manière car plus on approche du jan intérieur du joueur plus les cases valent des points, par ailleurs, il y a 4 zones définies de largeur 6, de telle sorte qu'un pion ne puisse sauter une zone.</p>
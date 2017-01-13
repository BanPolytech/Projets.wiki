<h1>Implémentation</h1>

<h2>Structures de données</h2>

L’échiquier est modélisé par un tableau d’entiers à 2 dimensions: 
```C
int T[ 25 ][ 2 ];
```
Chaque case de l’échiquier est modélisée par T[i][j] avec:
<ul>
	<li>i ∈ [|1,24|] : c’est le numéro de case (voir image de l’échiquier plus haut)</li>
<li>j ∈ {0,1} : </li>
<ul>
	<li>T[i][0] ∈ [|0,15|] : c’est le nombre de pions présent sur la case (ce nombre n’est pas limité par les règles du jeu)</li>
	<li>T[i][1] ∈ {0,1} : c’est le numéro du joueur auxquels appartiennent les pions sur la case</li>
	<ul>
		<li>= 0 pour l’Utilisateur</li>
		<li>= 1 pour l’IA</li>
	</ul>
</ul>
</ul>

Nous avons besoin de 4 autres variables pour modéliser correctement le tableau, ce sont des compteurs donc ils sont entiers:
<ul>
	<li>Cimetiere_IA et Cimetiere_U comptent le nombre de pions morts</li>
	<li>Sortie_IA et Sortie_U comptent le nombre de pions sorties de l’échiquier</li>
</ul>

```C
int Cimetiere_IA;
int Cimetiere_U;
int Sortie_IA;
int Sortie_U;
```
La fonction backtrack nécessite également l’existence d’une liste de coups possibles, cette liste sera modélisée par un tableau d’entiers:

```C
int Coups[];
```

<h2>Modules</h2>
<p>On envisage dans un premier temps le découpage modulaire suivant :</p>
<ul>
<li>Module <b>Initialisation</b> qui va initialiser l’interface graphique ainsi que les structures de données</li>
	<li>Module <b>Gameplay</b> qui va regrouper toutes les mécaniques du jeu traduites à partir des règles</li>
	<li>Module <b>IA</b> qui va faire vivre l’ordinateur en lui permettant de jouer de la meilleur des manières</li>
	<li>Module principal qui gérera les échanges entre le programme et son utilisateur</li>
</ul>
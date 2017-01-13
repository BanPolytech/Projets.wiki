<h1>Intelligence Artificielle</h1>

<h2>Fonction backtrack</h2>

L’intelligence artificielle agit à travers la fonction backtrack, cette fonction suit l'algorithme min-max qui est basé sur les arbres.

<p align="center">
<img src="http://mathias.hadji.etu.perso.luminy.univ-amu.fr/image_arbre_backtrack.png">
<br>
</p>
 
L'algorithme est récursif, il a pour paramètre la profondeur de la branche de l’arbre à laquelle on se trouve. L’algorithme évalue tous les coups possibles pour l’IA et toutes les réponses possibles du joueur jusqu’à une certaine profondeur: un nombre maximal de coups fixé selon la difficulté du jeu. 
À chaque feuille de l’arbre, une fonction évalue l'échiquier afin de savoir à quel point le coup sera favorable à l’IA. 
À chaque branche, si c’est le tour de l’IA, on garde la plus grande valeur évaluée et si c’est le tour du joueur, on garde la plus petite valeur évaluée car on est part du principe que le joueur joue le coup le plus favorable pour lui (et donc défavorable pour l’IA).

Voici notre algorithme min-max:

```C
Fonction backtrack( prof )
{
  C ←  coups possibles
  tmp ← +∞ ou -∞
  Si (prof < prof_max)   //si on se trouve sur une branche
  Alors:
  {
    pour c ∈ C   //pour chaque coup c possible
    {
      Jouer c
      v ← backtrack(prof + 1)
      tmp ← min(tmp, v) OU max(tmp, v)
      Annuler c
      Retourner tmp 
    }
    Retourner tmp
  }
  Sinon   //si on se trouve sur une feuille
  {
    v ← évalutation de l’échiquier
    Retourner v
  }
}
```

<h2> Optimisation de l'algorithme: la coupure Alpha-Bêta</h2>

L’algorithme min-max fait calculer à l’ordinateur la totalité des coups possibles, or, dans certains cas, le parcours de toutes les branches d’un arbre est inutile:

C’est pourquoi l’algorithme min-max est optimisé avec la coupure alpha-voici, alpha et bêta étants respectivement initialisés à -∞ et +∞, voici le nouvel algorithme:

```C
fonction ALPHABETA(P, alpha, beta) /* alpha est toujours inférieur à beta */
{
  Si (P est une feuille), Alors: 
  {
    retourner la valeur de P
  }
  Sinon
  {
    Si (P est un nœud Min)
    Alors
    {
      Val = ∞
      Pour tout enfant Pi de P, faire:
      {
        Val = Min(Val, ALPHABETA(Pi, alpha, beta))
        si alpha ≥ Val alors  /* coupure alpha */
        {
          retourner Val
        }finsi
        beta = Min(beta, Val)
      }Fin pour
    }Finsi
    Sinon
    {
      Val = -∞
      Pour tout enfant Pi de P, faire:
      {
        Val = Max(Val, ALPHABETA(Pi, alpha, beta)) 
        Si (Val ≥ beta) Alors:  /* coupure beta */
        {
          retourner Val
        }FinSi
        alpha = Max(alpha, Val)
      }FinPour
    }Finsinon
    Retourner Val
  }FinSinon
}
```

<h2>Implémentation</h2>

<h3>Structures de données</h3>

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

<h3>Modules</h3>
<p>On envisage dans un premier temps le découpage modulaire suivant :</p>
<ul>
<li>Module <b>Initialisation</b> qui va initialiser l’interface graphique ainsi que les structures de données</li>
	<li>Module <b>Gameplay</b> qui va regrouper toutes les mécaniques du jeu traduites à partir des règles</li>
	<li>Module <b>IA</b> qui va faire vivre l’ordinateur en lui permettant de jouer de la meilleur des manières</li>
	<li>Module principal qui gérera les échanges entre le programme et son utilisateur</li>
</ul>
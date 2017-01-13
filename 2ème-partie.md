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

<p align="center">
<img src="http://mathias.hadji.etu.perso.luminy.univ-amu.fr/image_arbre_alphabeta1.png">
<img src="http://mathias.hadji.etu.perso.luminy.univ-amu.fr/image_arbre_alphabeta2.png">
<img src="http://mathias.hadji.etu.perso.luminy.univ-amu.fr/image_arbre_alphabeta3.png">
<br>
</p>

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


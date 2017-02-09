<h1>Bilan d'avancement</h1>



A la fin de la période du Projet:

<ul>
<li>Esteban a terminé le module <b>gameplay.h</b></li>
<li>Mathias a terminé les modules <b>initialisation.h</b> et <b>interface.h</b></li>
<li>Nous avons tous les deux travaillé sur le module <b>IA.h</b> mais il n'est pas terminé</li>
</ul>

<p><br//></p>
<p><br//></p>
<h2>Module Initialisation:</h2>

Ce module est uniquement composé de la fonction **initialiser_pions_plateau()** et de la déclaration de la structure **coup**

```C

typedef struct coup {
	int joueur;
	int depart;
	int deplacement;
}coup, *tpc;

void initialiser_pions_plateau(int T[25])
{
	T[1]=-2;
	T[6]=5;
	T[8]=3;
	T[12]=-5;
	T[13]=5;
	T[17]=-3;
	T[19]=-5;
	T[24]=2;
}
```
<p><br//></p>
<p><br//></p>
<h2>Module Gameplay:</h2>

Ce module contient toutes les mécaniques de jeu permettant de faire une partie joueur contre joueur ou une partie joueur contre IA:

**tour_joueur()**: c'est une fonction qui a pour paramètre l'échiquier et le joueur qui s'apprête à jouer:

```C
void tour_joueur(int T[], int J, int *Cim_IA, int *Cim_U, int *S_IA, int *S_U) {


	/* Variables */
	int i, pos, de1, de2, d_double = 0;
	int tailleposs = 0, taillecoup = 0;
	int step;

	tpc poss;
	tpc coups;
	/*---------------*/


/* 	LANCER DES DES */

    srand(time(NULL)); // initialisation de rand
	de1 = lancer_de();
	de2 = lancer_de();

	printf("\n\n\nLancé des dés\nDé1:%d,  Dé2:%d\n\n",de1,de2);
	if(de1==de2)
		d_double = 1;

/* -------------------*/

/* 	------------------------ 
		BOUCLE DU TOUR
	------------------------ 
*/
	do {

	//	VERIFICATION DE L'ETAPE
	step = etape(T, J, *Cim_IA, *Cim_U, *S_IA, *S_U);

	//	GENERATION DU TABLEAU DE COUPS
	coups = coups_possibles(T, J, &taillecoup, step);
	display_pions_possibles(T, J, *Cim_IA, *Cim_U, *S_IA, *S_U);

		//	BOUCLE DU CHOIX D'UN COUP QUI SOIT POSSIBLE
		do {
			tailleposs = taillecoup;
			//	CHOIX DU PION QUE L'ON VEUT JOUER
			pos = choix_coup(T, J, step);
			display_coups_possibles(T, J, pos, de1, de2, *Cim_IA, *Cim_U, *S_IA, *S_U);


			//	GENERATION DU TABLEAU DE POSSIBILITES
			poss = possib_deplacement(T, de1, de2, coups, pos, &tailleposs);
				
			if (tailleposs <= 0) {
				free(poss);
				display_pions_possibles(T, J, *Cim_IA, *Cim_U, *S_IA, *S_U);

			}
		}while(tailleposs <= 0);


		//	CHOIX DU DEPLACEMENT ET MODIFICATION DU TABLEAU
		choix_deplacement(T, &de1, &de2, poss, tailleposs, Cim_IA, Cim_U, S_IA, S_U);

		//	AFFICHAGE DU TABLEAU/RESULTAT
		display(T, *Cim_IA, *Cim_U, *S_IA, *S_U);

		//	DES RESTANT
		printf("\nDés disponibles :\nDé1:  %d,        Dé2:  %d\n\n", de1, de2);

		//	DESALLOCATION MEMOIRE
		free(poss);
		free(coups);

	}while(de1 != 0 || de2 != 0);

}
```

<p><br//></p>
**lancer_de()** : cette fonction prend un entier "aléatoirement" et renvoie ce nombre modulo 6+1, elle représente un lancer de dé

```C
int lancer_de(void) 
{
	return rand()%6+1;
}
```
<p><br//></p>
**etape()**: cette fonction prend comme paramètre l’échiquier et le joueur en cours et renvoie l'étape dans laquelle on est:


<ul>
<li>0 si un pion du joueur est dans le cimetiere.</li>
<li>2 si tous les pions du joueur sont dans le jan intérieur de l'adversaire</li>
<li>1 sinon </li>
</ul>


```C
int etape(int T[], int J, int Cim_IA, int Cim_U, int S_IA, int S_U) 
{
	int i=0, sum=0;

	if (J == U1) {
		for (i = 0; i < 6; ++i)
		{
			sum += T[19+i];
		}
		if (sum - S_U == -15) {
			return 2;
		} else if (Cim_U > 0) {
			return 0;
		} else {
			return 1;
		}

	} else if ( J == U2 || J == IA) {
		for (i = 0; i < 6; ++i)
		{
			sum += T[1+i];
		}
		if (sum + S_IA == 15) {
			return 2;
		} else if (Cim_IA > 0) {
			return 0;
		} else {
			return 1;
		}
	} else {
		printf("----------> Probleme : verifier J\n");
		return -1;
	}
}
```

<p><br//></p>
**choix_coup()**: cette fonction prend comme paramètre l’échiquier (sans les sorties et cimetiere), le joueur et l'étape et renvoie la position du pion que le joueur a choisi de déplacer: 

```C
int choix_coup(int T[], int joueur, int step) 
{
	int pos;

	if(joueur == U1) {
		if(step == 0) {
			return pos = 0;
		}
		do {
			printf("Lequel de vos pions voulez-vous jouer?\nVeuillez indiquer le numéro de colonne :");
			scanf("%d",&pos);
			printf("\n");
		}while (T[pos] >= 0);
		printf("\n");
	} else if(joueur == U2) {
		if(step == 0) {
			return pos = 25;
		}
		do {
			printf("Lequel de vos pions voulez-vous jouer?\nVeuillez indiquer le numéro de colonne :");
			scanf("%d",&pos);
			printf("\n");
		}while (T[pos] <= 0);
		printf("\n");
	}

	return pos;
}
```

<p><br//></p>
**possib_deplacement()**: cette fonction renvoie un tableau composé des déplacement possibles  à partir de la position et des dés mis en paramètre avec l'echiquier

```C
tpc possib_deplacement(int T[], int de1, int de2, tpc c, int pos, int *taille) 
{

	tpc depl;
	depl = (tpc)malloc(sizeof(coup));
	int i=0, j=0;

	for(i=0; i < *taille; i++) {
		if ((c[i].depart == pos && c[i].deplacement == de1) || (c[i].depart == pos && c[i].deplacement == de2)) {
			depl = (tpc)realloc(depl, sizeof(coup) * (j + 1));
			depl[j] = c[i];
			j++;
		}
	}
	*taille = j;	//taille change pour la nouvelle taille de la table de "deplacements"
	return depl;

}
```

<p><br//></p>
**choix_deplacement()**: cette fonction demande au joueur quel déplacement il souhaite effectuer pour le pion choisi préalablement puis elle applique ce déplacement à l'échiquier

```C
void choix_deplacement(int T[], int *de1, int *de2, tpc poss, int taille, int *Cim_IA, int *Cim_U, int *S_IA, int *S_U) 
{

	int choix, i=0, j=0, g=0;

	do {
		i=0;
		printf("Veuillez choisir le coup que vous voulez jouer parmi ceux possibles\nVeuillez indiquer le numéro de colonne :");
		scanf("%d",&choix);
		if(poss[0].joueur == U1) {
			for(i=0;i<taille;i++) {
				if (choix == poss[i].depart + poss[i].deplacement) {
					if (T[choix] == 1) {
						T[choix] -= 1;
						*Cim_IA += 1;
					}
					if (poss[i].depart == 0) {
						*Cim_U -= 1;
					} else {
						T[poss[i].depart] += 1;
					}
					if (choix == 25) {
						*S_U += 1;
					} else {
						T[poss[i].depart + poss[i].deplacement] -= 1;
					}
					g=1;
					j = i;
					i = taille;
				}
			}
		} else if (poss[0].joueur == IA || poss[0].joueur == U2) {
			for(i=0;i<taille;i++) {
				if (choix == poss[i].depart - poss[i].deplacement) {
					if (T[choix] == -1) {
						T[choix] += 1;
						*Cim_U += 1;
					}
					if (poss[i].depart == 25) {
						*Cim_IA -= 1;
					} else {
						T[poss[i].depart] -= 1;
					}
					if (choix == 0) {
						*S_IA += 1;				
					} else {
						T[poss[i].depart - poss[i].deplacement] += 1;
					}
					g=1;
					j = i;
					i = taille;
				}
			}
		}

	}while(!g);

	if(poss[j].deplacement == *de1) {
		*de1=0;
	} else if (poss[j].deplacement == *de2) {
		*de2=0;
	}

}
```


<p><br//></p>
**coups_possibles()**: cette fonction renvoie un tableau composé de tous les coups du joueur possibles à partir de toutes les combinaisons de dé et pour chaque pions disponibles

```C
tpc coups_possibles(int T[], int joueur, int *taille, int step) 
{

	tpc poss;
	poss = (tpc)malloc(sizeof(coup));


	int k=0, i=0, j=0;

	if (step > 0) {
		for (i = 1; i < TMAX; ++i) {
			if((joueur == IA || joueur == U2) && T[i] > 0) {
				for (j = 1; j <= 6; ++j) {
					if(i - j > 0 && T[i - j] >= -1) {
						poss = (tpc)realloc(poss, sizeof(coup) * (k + 1));
						poss[k] = definir_coup(joueur, i, j);
						k++;
					} else if (i - j == 0  && step == 2) {
						poss = (tpc)realloc(poss, sizeof(coup) * (k + 1));
						poss[k] = definir_coup(joueur, i, j);
						k++;
					}
				}
			} else if (joueur == U1 && T[i] < 0) {
				for (j = 1; j <= 6; ++j) {
					if(i + j < 25 && T[i + j] <= 1) {
						poss = (tpc)realloc(poss, sizeof(coup) * (k + 1));
						poss[k] = definir_coup(joueur, i, j);
						k++;
					} else if (i + j == 25 && step == 2) {
						poss = (tpc)realloc(poss, sizeof(coup) * (k + 1));
						poss[k] = definir_coup(joueur, i, j);
						k++;
					}
				}
			}
		}
	} else if (step == 0) {
		if(joueur == IA || joueur == U2) {
			for (i=1; i<=6; i++) {
				if(T[25 - i] >= -1) {
						poss = (tpc)realloc(poss, sizeof(coup) * (k + 1));
						poss[k] = definir_coup(joueur, 25, i);
						k++;
				}
			}
		} else if (joueur == U1) {
			for (i=1; i<=6; i++) {
				if(T[0 + i] <= 1) {
						poss = (tpc)realloc(poss, sizeof(coup) * (k + 1));
						poss[k] = definir_coup(joueur, 0, i);
						k++;
				}
			}
		}
	}
		
	*taille = k;
	return poss;
}
```

<p><br//></p>
**definir_coup()**: cette fonction renvoie un coup ayant pour composants ceux indiqués en paramètre

```C
coup definir_coup(int joueur, int depart, int deplacement) 
{
	coup c;
	c.joueur = joueur;
	c.depart = depart;
	c.deplacement = deplacement;

	return c;
}
```

<p><br//></p>
<p><br//></p>
<h2>Module Interface:</h2>

Ce module contient toutes les fonctions permettant d'afficher l'échiquier en console:

**afficher()**: cette fonction affiche le contenu des cases 
```C
void afficher(int T[25])
{
	int i;
	
	for (i=1;i<13;i++)
		printf("%d: %d    %d: %d\n",i,T[i],i+13,T[i+13]);
	printf("\n");
}
```
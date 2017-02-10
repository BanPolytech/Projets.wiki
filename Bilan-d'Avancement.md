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

Le premier élément de ce module est la déclaration de la directive processeur **couleur()** qui permet d'afficher de la couleur dans la console Linux:

```C
#ifndef COULEURS
#define COULEURS

#define couleur(param) printf("\033[%sm",param)


#endif
```

Ainsi, pour afficher du texte en rouge, il faut effectuer la commande **couleur("31");**, afficher le texte avec **printf()** puis réinitialiser la commande **couleur("0");**


Dans un environnement Windows, cette directive processeur serait remplacée par la fonction:
```C
void color(int t,int f)
{
        HANDLE H=GetStdHandle(STD_OUTPUT_HANDLE);
            SetConsoleTextAttribute(H,f*16+t);
}
```

Ce module contient également toutes les fonctions permettant d'afficher l'échiquier en console:

**afficher()**: cette fonction affiche le contenu des cases de l'échiquier simplement de manière peu lisible, elle nous permettait de connaître l'état de l'échiquier pendant nos tests sans se soucier des problèmes d'affichage.
```C
void afficher(int T[25])
{
	int i;
	
	for (i=1;i<13;i++)
		printf("%d: %d    %d: %d\n",i,T[i],i+13,T[i+13]);
	printf("\n");
}
```

<p><br//></p>
**display()**: cette fonction affiche l'échiquier dans la console de manière lisible et intuitive. 
Voici ce qu'elle renvoie en début de partie:

<p align="center">
<img src="http://mathias.hadji.etu.perso.luminy.univ-amu.fr/image_display.png">
<br>
</p>

Les O représentent les pions de l'IA ou de J2 et les X représentent les pions de J1. 

Voici son code:

```C
void display(int T[25], int Cimetiere_IA, int Cimetiere_U, int Sortie_IA, int Sortie_U)
{
	int k,i; //k: case du pion|i: hauteur du pion dans sa case
	
	k=13;
	printf("\n");
	printf("   14  16  18    19  21  23\n");
	printf(" 13  15  17        20  22  24\n");
	printf(" ____________________________\n");
	printf("|%c'%c'%c'%c'%c'%c |%c |%c'%c'%c'%c'%c'%c |\\ Sortie : %d \n", pion(T[13],1),pion(T[14],1), pion(T[15],1), pion(T[16],1), pion(T[17],1), pion(T[18],1), pion(Cimetiere_IA,1), pion(T[19],1),pion(T[20],1), pion(T[21],1), pion(T[22],1), pion(T[23],1), pion(T[24],1), Sortie_U);
	printf("|%c %c %c %c %c %c |%c |%c %c %c %c %c %c |\\  \n", pion(T[13],2),pion(T[14],2), pion(T[15],2), pion(T[16],2), pion(T[17],2), pion(T[18],2), pion(Cimetiere_IA,2), pion(T[19],2),pion(T[20],2), pion(T[21],2), pion(T[22],2), pion(T[23],2), pion(T[24],2));	
	printf("|%c %c %c %c %c %c |%c |%c %c %c %c %c %c |\\  \n", pion(T[13],3),pion(T[14],3), pion(T[15],3), pion(T[16],3), pion(T[17],3), pion(T[18],3), pion(Cimetiere_IA,3), pion(T[19],3),pion(T[20],3), pion(T[21],3), pion(T[22],3), pion(T[23],3), pion(T[24],3));	
	printf("|%c %c %c %c %c %c |%c |%c %c %c %c %c %c |\\  \n", pion(T[13],4),pion(T[14],4), pion(T[15],4), pion(T[16],4), pion(T[17],4), pion(T[18],4), pion(Cimetiere_IA,4), pion(T[19],4),pion(T[20],4), pion(T[21],4), pion(T[22],4), pion(T[23],4), pion(T[24],4));	

	printf("|");
	for (k=13;k<18;k++) pion_mil(T[k]);
	pion_mil(T[k]);
	printf("|");
	pion_mil(Cimetiere_IA);
	printf("|");
	for (k=19;k<24;k++) pion_mil(T[k]);
	pion_mil(T[k]);
	printf("|\\\n");

	printf("|            |  |            |\\\n");

	printf("|");
	for (k=12;k>7;k--) pion_mil(T[k]);
	pion_mil(T[k]);
	printf("|");
	pion_mil(Cimetiere_U);
	printf("|");
	for (k=6;k>1;k--) pion_mil(T[k]);
	pion_mil(T[k]);
	printf("|\\\n");

	printf("|%c %c %c %c %c %c |%c |%c %c %c %c %c %c |\\  \n", pion(T[12],4),pion(T[11],4), pion(T[10],4), pion(T[9],4), pion(T[8],4), pion(T[7],4), pion(Cimetiere_U,4), pion(T[6],4),pion(T[5],4), pion(T[4],4), pion(T[3],4), pion(T[2],4), pion(T[1],4));	
	printf("|%c %c %c %c %c %c |%c |%c %c %c %c %c %c |\\  \n", pion(T[12],3),pion(T[11],3), pion(T[10],3), pion(T[9],3), pion(T[8],3), pion(T[7],3), pion(Cimetiere_U,3), pion(T[6],3),pion(T[5],3), pion(T[4],3), pion(T[3],3), pion(T[2],3), pion(T[1],3));	
	printf("|%c %c %c %c %c %c |%c |%c %c %c %c %c %c |\\  \n", pion(T[12],2),pion(T[11],2), pion(T[10],2), pion(T[9],2), pion(T[8],2), pion(T[7],2), pion(Cimetiere_U,2), pion(T[6],2),pion(T[5],2), pion(T[4],2), pion(T[3],2), pion(T[2],2), pion(T[1],2));	
	printf("|%c,%c,%c,%c,%c,%c |%c |%c,%c,%c,%c,%c,%c |\\ Sortie : %d \n", pion(T[12],1),pion(T[11],1), pion(T[10],1), pion(T[9],1), pion(T[8],1), pion(T[7],1), pion(Cimetiere_U,1), pion(T[6],1),pion(T[5],1), pion(T[4],1), pion(T[3],1), pion(T[2],1), pion(T[1],1), Sortie_IA);
	printf(" TTTTTTTTTTTTTTTTTTTTTTTTTTTT\\\n");
	printf(" 12  10   8         5   3   1\n");
	printf("   11  9    7     6   4   2\n");
	printf("\n");
}
```

<p><br//></p>
Cette fonction fait appel à 2 autres fonctions: **pion()** pour l'affichage des pions à l'intérieur des flèches et **pion_mil()** pour l'affichage des pions au sommet des flèches

```C
char pion(int c,int i) //Renvoie un char représentant un pion IA 0
{									//un pion adversaire X, ou le vide		
	if (i > abs(c))
		return ' ';
	else if (c>0)
		return 'O';
	else
		return 'X';
}

void pion_mil(int c)
{	
	if (abs(c) < 5)
		printf("  ");
	else if (abs(c) >= 10)
		printf("1%c",abs(c)%10+48);
	else if (abs(c) > 5 )
		printf("%c ",abs(c)+48);
	else if (c > 0)
		printf("O ");
	else
		printf("X ");
}
```

**pion()** renvoie un chaine de caractère: un espace, un X ou un O, ainsi on peut affficher une ligne de l'échiquier facilement avec un seul appel de **printf()**.

**pion_mil()** ne renvoie quant à elle rien car elle affiche elle même la chaine de caractère correspondant au pion, ceci est dû au fait que les cases au sommet des flèches peuvent afficher un entier dans le cas ou la flèche contient plus de 5 pions.

**display_pions_possibles()**: cette fonction affiche l'échiquier en mettant les pions disponibles du joueur en couleur (rouge pour J1 et vert pour l'IA ou J2), voici ce qu'elle renvoie:

<p align="center">
<img src="http://mathias.hadji.etu.perso.luminy.univ-amu.fr/image_display_pions1.png">
<br>
<img src="http://mathias.hadji.etu.perso.luminy.univ-amu.fr/image_display_pions2.png">
<br>
</p>

Cette fonction fait appel aux fonctions **display_pions_possibles_cim()** et **display_pions_possibles_gen()**, des fonctions faisait plus d'une centaine de lignes chacunes et faisant elles mêmes appel aux fonctions:

<ul>
<li><b>possibles_pion_mil_J1()</b> et <b>possibles_pion_mil_J2()</b> affichant les pions disponibles au sommet des flèches</li>
<li><b>possibles_pion_haut_J1()</b> et <b>possibles_pion_haut_J2()</b> affichant les pions disponibles en haut du plateau</li>
<li><b>possibles_pion_bas_J1()</b> et <b>possibles_pion_bas_J2()</b> affichant les pions disponibles en bas du plateau</li>
<li><b>possibles_pion_J1()</b> et <b>possibles_pion_J2()</b> affichant les pions disponibles dans le reste du plateau</li>
</ul>

Ces fonctions utilisent le même principe que **pion_mil()**.

**display_coups_possibles()**: à partir de la position d'un de ses pions, cette fonction affiche les cases dans lesquelles le joueur peut déplacer son pion, elle renvoie:


<p align="center">
<img src="http://mathias.hadji.etu.perso.luminy.univ-amu.fr/image_display_pions3.png">
<br>
<img src="http://mathias.hadji.etu.perso.luminy.univ-amu.fr/image_display_pions4.png">
<br>
</p>

Cette fonction fait appel aux fonctions **display_coups_possibles_cim()**, **display_coups_possibles_gen()**, **possibles_coups_J1()**, **possibles_coups_mil_J1()**, **possibles_coups_J2()**et **possibles_coups_mil_J2()**


<p><br//></p>
<p><br//></p>
<h2>Module IA:</h2>

Ce module contient toutes les fonctions permettant à l'IA de choisir le meilleur coup qu'elle puisse effectuer.
Il contient 3 variables constantes: 
<ul>
<li>PROF_MAX qui sera définie à 4 dans le cadre de notre projet, la difficulté à battre l'IA augmente avec cette constante</li>
<li>MIN = 0, c'est le plus petit score associé à un échiquier, il remplace -∞ dans l’algorithme backtrack</li>
<li>MIN = 8 * 15 = 120, c'est le plus gros score associé à un échiquier, il remplace +∞ dans l’algorithme backtrack</li>
</ul>

**backtrack_rec()**: cette fonction correspond à la fonction back_track telle qu'elle nous a été présentée.
```C
int backtrack_rec(int profondeur, int T[], int *Cim_IA, int *Cim_U, int *S_IA, int *S_U )
{
	//printf("Récursion de back track profondeur %d\n",profondeur );

	tpc C;
	int tmp, nbcoup,joueur,step,c,eval;
	int mange = 0, sort = 0;

	joueur=profondeur%2;
	step = etape(T, joueur, *Cim_IA, *Cim_U, *S_IA, *S_U);

	//C <- COUPS POSSIBLES
	C=coups_possibles(T, joueur, &nbcoup, step);

	//INITIALISATION DE TMP
	tmp = (joueur) ? MAX : MIN;

	if (profondeur < PROF_MAX)
	{ //On est sur un noeud
		//POUR c ∈ C
		for (c=0; c<nbcoup; c++) 
		{
			mange = 0; sort = 0;
			jouer(C[c], T, Cim_IA, Cim_U, S_IA, S_U, &mange, &sort);
			eval=backtrack_rec(profondeur + 1, T, Cim_IA, Cim_U, S_IA, S_U );
			tmp = (joueur) ?  min(tmp, eval) : max (tmp, eval); 
			dejouer(C[c], T, Cim_IA, Cim_U, S_IA, S_U, &mange, &sort); 
		}
		return tmp;
	}
	else
	{ //On est sur une feuille
		eval=evaluer(T);
		return eval;
	}
}
```

**backtrack()**: cette fonction est la fonction d'appel de bactrack_rec(). Elle   on applique l'algorithme backtrack afin de connaitre le meilleur score que ce coup peut entraîner puis on compare ce score avec le meilleur score qu'on a retenue, si le nouveau score est le plus grand, alors on retiens son indice dans 

<ul>
<li>On initialise une variable temporaire <i>tmp</i> à MIN</li>
<li>On initialise un tableau de coup possible pour l'IA avec les dés qu'elle a obtenu</li>
<li>Pour chaque coup possible:</li>
<ul>
<li>On joue ce coup</li>
<li>On applique <b>backtrack-rec</b> à l'échiquier et on affecte le score obtenu à une variable <i>score</i></li>
<li>On déjoue ce coup</li>
<li>Si <i>score</i> est supérieur à <i>tmp</i>, alors on affecte ce score à <i>tmp</i> et on retiens l'indice du coup dans le tableau des coups possibles</li>
</ul>
<li>On retourne le coup dont l'indice est celui retenue par la boucle for</li>
</ul>

```C
coup backtrack(int de1, int de2, int T[], int *Cim_IA, int *Cim_U, int *S_IA, int *S_U )
{
	tpc CoupsPoss, coups;
	coup choix;
	int c, step, taillecoup = 0, tailleposs = 0, tmp,score, num_choix;
	int mange = 0, sort = 0;

	step = etape(T, IA, *Cim_IA, *Cim_U, *S_IA, *S_U);
	coups = coups_possibles(T, IA, &taillecoup, step); //tous les coups avec toutes combinaisons de dés 

	do {
		CoupsPoss = possib_deplacement_departIA(T, de1, de2, coups, &tailleposs);
		if(tailleposs <= 0) {
			free(CoupsPoss);
		}
	}while(tailleposs <= 0);
	tmp = MIN;

	for (c= 0; c < tailleposs; c++)
	{

		printf("Appel de backtrack_rec \n");

		mange = 0; sort = 0;
		jouer(CoupsPoss[c], T, Cim_IA, Cim_U, S_IA, S_U, &mange, &sort);
		score = backtrack_rec(1, T, Cim_IA, Cim_U, S_IA, S_U);
		dejouer(CoupsPoss[c], T, Cim_IA, Cim_U, S_IA, S_U, &mange, &sort);
		if (score > tmp)
		{
			num_choix = c;
			tmp = score;
		}
	}
	return CoupsPoss[num_choix];
}
```

**evaluer()**: Cette fonction évalue l'échiquier tel qu'on l'a expliqué dans l'analyse:
```C
int evaluer(int T[])
{
	int k, somme=0;
	for (k=1; k<24; k++)
	{
		if (k>=19 && k<=24 && T[k]>0)
			somme+=1*T[k];
		else if (k>=13 && k<=18 && T[k]>0)
			somme+=2*T[k];
		else if (k>=7 && k<=12 && T[k]>0)
			somme+=4*T[k];
		else if (k>=1 && k<=6 && T[k]>0)
			somme+=8*T[k];
	}
	return somme;
}
```

**possib_deplacement_departIA()**: cette fonction permet de retenir tous les coups que l'IA peut avec avec ses dés parmis tous les coups possibles, elle rencoie donc un tableau de coups
```C
tpc possib_deplacement_departIA(int T[], int de1, int de2, tpc c, int *taille) 
{
	tpc depl;
	depl = (tpc)malloc(sizeof(coup));
	//printf("malloc depl\n");
	int i=0, j=0;

	for(i=0; i < *taille; i++) {\
		if (c[i].deplacement == de1 || c[i].deplacement == de2) {
			depl = (tpc)realloc(depl, sizeof(coup) * (j + 1));
			depl[j] = c[i];
			j++;
		}
	}
	*taille = j;	//taille change pour la nouvelle taille de la table de "deplacements"
	return depl;
}
```

**min()** et **max()** sontdes fonctions élémentaires utilisées dans un algrotihme backtrack:
```C
int min(int a,int b)
{
	return (a <= b) ? a : b;
} 

int max(int a,int b)
{	
	return (a > b) ? a : b; 
}
```


**jouer()** et **dejouer()** sont des fonctions qui appliquent ou annulent un coup rentré en paramètre à l'échiquier:
```C
void jouer(coup coup_a_jouer, int T[], int *Cim_IA, int *Cim_U, int *S_IA, int *S_U, int * mange, int * sort)
{
	if(coup_a_jouer.joueur == U1) {
		if (T[coup_a_jouer.depart + coup_a_jouer.deplacement] == 1) {
			T[coup_a_jouer.depart + coup_a_jouer.deplacement] -= 1;
			*Cim_IA += 1;
			*mange = 1;
		}
		if (coup_a_jouer.depart == 0) {
			*Cim_U -= 1;
		} else {
			T[coup_a_jouer.depart] += 1;
		}
		if (coup_a_jouer.depart + coup_a_jouer.deplacement == 25) {
			*S_U += 1;
			*sort = 1;
		} else {
			T[coup_a_jouer.depart + coup_a_jouer.deplacement] -= 1;
		}
	} else if (coup_a_jouer.joueur == IA) {
		if (T[coup_a_jouer.depart + coup_a_jouer.deplacement] == -1) {
			T[coup_a_jouer.depart + coup_a_jouer.deplacement] += 1;
			*Cim_U += 1;
			*mange = 1;
		}
		if (coup_a_jouer.depart == 25) {
			*Cim_IA -= 1;
		} else {
			T[coup_a_jouer.depart] -= 1;
		}
		if (coup_a_jouer.depart + coup_a_jouer.deplacement == 0) {
			*S_IA += 1;
			*sort = 1;			
		} else {
			T[coup_a_jouer.depart - coup_a_jouer.deplacement] += 1;
		}
	}
}

void dejouer(coup coup_a_jouer, int T[], int *Cim_IA, int *Cim_U, int *S_IA, int *S_U, int * mange, int * sort)
{
	if(coup_a_jouer.joueur == U1) {
		if (*mange == 1) {
			T[coup_a_jouer.depart + coup_a_jouer.deplacement] += 1;
			*Cim_IA -= 1;
		}
		if (coup_a_jouer.depart == 0) {
			*Cim_U += 1;
		} else {
			T[coup_a_jouer.depart] -= 1;
		}
		if (*sort == 1) {
			*S_U -= 1;
		} else {
			T[coup_a_jouer.depart + coup_a_jouer.deplacement] += 1;
		}
	} else if (coup_a_jouer.joueur == IA) {
		if (*mange == 1) {
			T[coup_a_jouer.depart + coup_a_jouer.deplacement] -= 1;
			*Cim_U -= 1;
		}
		if (coup_a_jouer.depart == 25) {
			*Cim_IA += 1;
		} else {
			T[coup_a_jouer.depart] += 1;
		}
		if (*sort == 1) {
			*S_IA -= 1;				
		} else {
			T[coup_a_jouer.depart - coup_a_jouer.deplacement] -= 1;
		}
	}
}
```


**tour_IA()**: cette fonction joue le rôle de **tour_joueur()** pour l'IA, elle choisit le coup avec **back_track()** et le joue avec **jouer()**
```C
void tour_IA(int T[], int *Cim_IA, int *Cim_U, int *S_IA, int *S_U) 
{
	coup coup_choisi;
	int de1, de2, mange = 0, sort = 0;

	printf("\n\nTOUR DE L'IA\n");

	srand(time(NULL)); // initialisation de rand
	de1 = lancer_de();
	de2 = lancer_de();

	printf("Dés qu'obtiens l'IA: de1: %d   de2: %d\n\n",de1,de2 );

	coup_choisi=backtrack(de1, de2, T, Cim_IA, Cim_U, S_IA, S_U );
	jouer(coup_choisi, T, Cim_IA, Cim_U, S_IA, S_U, &mange, &sort);
	display(T, *Cim_IA, *Cim_U, *S_IA, *S_U);

	printf("\nFIN DU TOUR DE L'IA\n\n");
}
```
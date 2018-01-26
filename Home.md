I.] Notice d’utilisation
Discrete system est un logiciel libre de droit, vous pouvez le redistribuer et/ou le modifier. Vous pouvez consulter le site du projet pour savoir si de nouvelles mises à jour sont disponibles (https://github.com/phoenixcuriosity/Discrete_system).
Ce logiciel permet d’analyser et de simuler le comportement d’un système à temps discret.
Pour analyser ou simuler le système à temps discret plusieurs choix s’offrent à vous.
1)	Saisir une fonction de transfert à temps discret
2)	Saisir un système d’état à temps discret (matrices de commandabilité)
Un passage de la fonction de transfert vers un système d’état est présent pour faciliter la saisie.
Le logiciel se démarre avec le fichier Discrete system.exe, celui-ci se présente sous la forme d’une console où vous pouvez interagir avec le programme. 
Chaque saisie doit finir par l’appui sur « Entrée » / retour chariot pour être prise en compte.

A] Fichiers
	Lors du démarrage de Discrete system, plusieurs fichiers sont créés dans le même dossier que celui du logiciel, ceux-ci sont au nombre de 4. 

-	log.txt : permet de conserver les traces de ce qu’il y avait sur la console. ATTENTION ce fichier est écrasé à chaque démarrage du logiciel.
-	ReponseTemporelle.txt : conserve la réponse temporelle du système à temps discret excité par un signal d’entrée. Le format interne du fichier est : « le temps, signal d’entrée, signal de sortie ». ATTENTION ce fichier est écrasé à chaque démarrage du logiciel.
-	Bode.txt : conserve le diagramme de Bode de la fonction de transfert. Le format interne du fichier est « Ꙍ, gain(en dB), phase(°) ». ATTENTION ce fichier est écrasé à chaque démarrage du logiciel.
-	load.txt : permet d’importer une réponse temporelle, si le fichier existe alors il ne sera pas écrasé. ATTENTION le format interne doit correspondre à « temps , amplitude »

B] Analyse de la fonction de transfert à temps discret
	Plusieurs analyses sont possibles à partir de la fonction de transfert : 
-	Tableau de Jury permettant de conclure sur la stabilité du système.
-	Diagramme de Bode permettant la représentation graphique du comportement fréquentiel du système.
	Il faut tout d’abord saisir une fonction de transfert (1)
	Création de la fonction de transfert :
a)	À partir du menu principal tapez 1 pour entrer dans le menu fonction de transfert.
b)	Une fois dans le menu fonction de transfert, tapez 1 pour créer votre fonction de transfert, il vous sera demandé le temps d’échantillonnage de la fonction de transfert puis l’ordre et les coefficients du numérateur et du dénominateur.
	Une fois créer, vous pouvez afficher la fonction de transfert pour vérifier votre saisie en tapant 3.
	Si vous voulez changer un coefficient ou autre attribut tapez 2 pour modifier la fonction de transfert et vous retrouvez au menu edit fonction. 
Vous pouvez maintenant utiliser les fonctions d’analyse de la fonction de transfert.
Pour savoir si votre fonction système est stable en utilisant le tableau de Jury, taper 4. Si le dénominateur est d’ordre 2 ou inférieur, seules 3 conditions sont vérifiées autrement 4 conditions sont vérifiées.
Pour afficher le diagramme de Bode sous forme Ꙍ (Hz), gain(en dB) et la phase(°) tapez 5, ces résultats seront enregistrés dans le fichier Bode.txt, pour cela il vous sera demandé Ꙍmin, Ꙍmax et le nombre de points à tracer.

C] Analyse et simulation avec le système d’état à temps discret
	Dans le menu principal tapez 2 pour entrer dans le menu Discrete System.
Le système d’état peut être obtenue de 2 manières, soit par la saisie des différentes matrices (A, B, C et D) soit par la fonction de passage de la fonction de transfert à temps discret en système à temps discret.
Si vous avez déjà créé votre fonction de transfert alors tapez 2 pour calculer les matrices à partir de la fonction de transfert.
Si vous n’avez pas de fonction de transfert, vous pouvez saisir une à une les différentes matrices en tapant 1.
Lorsque toutes les matrices sont définies vous pouvez alors simuler la réponse du système à une excitation en tapant 3, pour cela il vous sera demandé de quel type est l’entrée souhaitée avec son nombre d’échantillons ainsi que l’amplitude ou la rampe. Enfin, il vous sera demandé les conditions initiales sous la forme d’une matrice à une colonne et n lignes ; la matrice est remplie par défaut par des zéros en tapant 1, la condition initiale sera celle par défaut, si vous voulez changer les conditions initiales tapez 2 et rentrez les coefficients un à un. 
La simulation s’effectue et s’affiche sous le format :
 « le temps, signal d’entrée, signal de sortie » de plus ces résultats sont archivés dans le fichier ReponseTemporelle.txt.


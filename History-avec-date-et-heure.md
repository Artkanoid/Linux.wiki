Afficher les dates des commandes dans l'historique (history) de bash ou d'autres shells, mais cela dépend de la configuration de ton environnement.

Pour Bash, voici comment faire :
1. Afficher les dates dans l'historique en ligne de commande
Tu peux utiliser cette commande pour afficher l'historique avec les dates :

	HISTTIMEFORMAT='%F %T ' history

Cela affichera les commandes avec la date et l'heure au format YYYY-MM-DD HH:MM:SS.

2. Rendre cela permanent
Ajoute cette ligne dans ton fichier ~/.bashrc :

	export HISTTIMEFORMAT='%F %T '

Puis recharge le fichier :

	source ~/.bashrc

Pour revenir à l'affichage normal de la commande history (c’est-à-dire sans les dates), il suffit de désactiver la variable HISTTIMEFORMAT.
Commande à exécuter :

	unset HISTTIMEFORMAT

Pour afficher le nom du hostname en couleur dans ton terminal, tu peux le faire de plusieurs façons selon ce que tu veux exactement :

🔹 1. Afficher le hostname en couleur dans le prompt (PS1)
Si tu veux que le nom du serveur apparaisse en couleur à chaque ligne de commande, modifie la variable PS1 dans ton ~/.bashrc.
Par exemple, pour afficher le hostname en bleu :

export PS1='\[\e[34m\]\h\[\e[0m\] \u@\w\$ '

	• \h : hostname
	• \u : utilisateur
	• \w : répertoire courant
	• \e[34m : bleu
	• \e[0m : reset couleur
Tu peux tester directement dans ton terminal :

PS1='\[\e[34m\]\h\[\e[0m\] \u@\w\$ '

Et si ça te plaît, ajoute-le dans ton ~/.bashrc pour le rendre permanent.

🔹 2. Afficher le hostname en couleur dans une commande
Si tu veux juste afficher le hostname en bleu ponctuellement :

echo -e "\e[34m$(hostname)\e[0m"


🔹 Couleurs disponibles (codes ANSI)
	• \e[31m : rouge
	• \e[32m : vert
	• \e[33m : jaune
	• \e[34m : bleu
	• \e[35m : magenta
	• \e[36m : cyan
	• \e[0m : reset

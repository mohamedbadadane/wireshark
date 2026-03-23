# wireshark
1 Quels protocoles ont été utilisés dans la trace réseau capturée ? Indique comment tu as eu cette information (quelle fenêtre, éventuellement quelle ligne ou quelle colonne)?
- les protocoles utilisés dans la trace réseau capturée sont les protocoles ARP et ICMP , nous pouvons les apercevoir dans la colones protocol dans la liste des paquets

2 Quelles sont les adresses IP et les adresses MAC des interfaces ayant échangé des informations ?
- les adresses ip qui ont échangé des informations sont : 10.1.1.1 ; 10.1.1.2 et les adresses MAC : 00:50:79:66:68:00 ; 00:50:79:66:68:01

3 Quel filtre d'affichage permet de ne plus afficher les paquets ARP ?
- le filtre ICMP nous permet de ne voir que les protocoles ICMP et donc ne plus voir les protocoles ARP

4 Quelles informations sont disponibles dans la colonne info de la liste des paquets pour la ligne 3 ?
- la commande utilisée , id du paquet , les numéros de séquence et le TTL

5 Le paquet N°8 est-il une question ou une réponse ? et quel est le paquet correspondant (la question, si c'est une réponse ou la réponse, si c'est une question ?
- le paquet numero 8 est une reponse au paquet numero 7

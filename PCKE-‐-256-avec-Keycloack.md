Fait référence à l'algorithme de hachage SHA-256 utilisé dans le flux PKCE (Proof Key for Code Exchange).
Dans le contexte de l'authentification OAuth 2.0 avec PKCE, voici ce que cela signifie :

Le flux PKCE est une extension de sécurité du flux standard "Authorization Code" d'OAuth 2.0
S256 indique que l'algorithme SHA-256 est utilisé pour créer le code challenge à partir du code verifier
Le processus fonctionne ainsi :

L'application génère un code verifier aléatoire
Ce code est haché avec SHA-256, puis encodé en Base64URL pour former le code challenge
Le code challenge est envoyé à Keycloak lors de la demande d'autorisation
Plus tard, l'application envoie le code verifier original lors de l'échange du code d'autorisation
Keycloak applique le même hachage au code verifier reçu et vérifie qu'il correspond au code challenge initial



Cette méthode S256 est recommandée (plutôt que la méthode "plain") car elle protège contre les attaques d'interception, puisque même si un attaquant intercepte le code challenge, il ne peut pas déduire le code verifier original en raison de la nature unidirectionnelle du hachage SHA-256.
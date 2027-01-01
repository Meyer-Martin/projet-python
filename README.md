# Client et serveur TCP en Python

Un petit serveur TCP qui accepte des connexions et répond à des commandes, avec son client en ligne de commande. C'est un de mes premiers projets, réalisé en juin 2019 pour apprendre les **sockets** et les **threads**, sans bibliothèque externe.

## Comment ça marche

```mermaid
sequenceDiagram
    participant C as client.py
    participant S as server_class.py
    C->>S: connexion TCP sur 127.0.0.1:80
    S->>S: nouveau thread pour ce client
    C->>S: 1
    S-->>C: adresse IP du client
```

| Choix | Effet |
| --- | --- |
| `1` | Le serveur renvoie l'adresse IP du client |
| `2` | Prévu pour renvoyer le port, **pas encore codé** |
| `3` | Le serveur répond `end` et ferme la connexion |

Le serveur crée un thread par connexion, pour ne pas bloquer les autres clients pendant qu'il en écoute un.

## Fichiers

- `server_class.py` : le serveur et la classe `ClientThread`.
- `client.py` : le client et son menu.
- `projet.py` : un essai à part, qui lance une commande système depuis Python.

## Lancer le projet

Il faut Python 3, et rien d'autre. Sous Linux, le port 80 demande les droits administrateur. Pour s'en passer, remplacez `80` par `8080` dans `s.bind` (serveur) et `s.connect` (client).

```bash
# Terminal 1
sudo python3 server_class.py

# Terminal 2
python3 client.py
```

Le client envoie une seule commande par lancement. Arrêtez-le ensuite avec `Ctrl+C`.

## État et limites

Testé sous Linux en janvier 2027 : les choix 1 et 3 répondent.

- **Avec plusieurs clients, la réponse part au dernier connecté.** Le thread utilise la variable globale `clientsocket` au lieu de `self.clientsocket`.
- Le serveur ne détecte pas la déconnexion d'un client et boucle à vide. Il faudrait arrêter le thread quand `recv` ne renvoie plus rien.
- TCP transmet un flux, pas des messages : deux envois rapprochés peuvent arriver collés. Un séparateur, comme un retour à la ligne, réglerait ce point.

Je garde ce code tel quel, comme point de départ de mon parcours.

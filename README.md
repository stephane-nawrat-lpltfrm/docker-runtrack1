# Docker RUNTRACK1 — Stéphane Nawrat
## La Plateforme — Mars 2026

**Environnement :** macOS 15.7.1 + OrbStack  
**Date :** 17 mars 2026

---

## Job 01 — Hello World

**Commande exécutée :**
```bash
docker run hello-world
```

**Résultat :** Message de bienvenue Docker affiché.

**Observation :** Premier contact avec Docker. L'image est téléchargée depuis Docker Hub, un container éphémère est créé, exécute son programme, puis s'arrête. Concept image → container bien compris.

![Hello World](job01-hello-world.png)

---

## Job 02 — Déployer Mario

**Commandes exécutées :**
```bash
docker pull sevenajay/mario:latest
docker run -d -p 4545:80 --name mario-game sevenajay/mario:latest
docker ps
docker stop mario-game
```

**Résultat :** Jeu Mario accessible sur http://localhost:4545

**Observation :** Port mapping compris (4545 Mac → 80 container). Mode detach permet de continuer à utiliser le terminal pendant que le service tourne. Le jeu fonctionne parfaitement, démontre qu'un service web complet peut tourner isolé dans un container.

![Mario Browser](job02-mario-browser.png)
![Mario Docker PS](job02-mario-docker-ps.png)

---

## Job 03 — Monitoring

**Commandes exécutées :**
```bash
docker ps
docker ps -a
docker images
docker volume ls
docker network ls
```

**Résultat :** Vue complète de l'état Docker (containers, images, volumes, réseaux).

**Observation :** Différence entre containers actifs (ps) et tous les containers (ps -a) bien comprise. Les images téléchargées restent en local même après arrêt des containers. Volumes Penpot visibles (projet d'hier).

![Monitoring](job03-monitoring.png)

---

## Job 04 — Nginx modifié

**Commandes exécutées :**
```bash
docker run -d -p 8080:80 --name nginx-test nginx
docker exec -it nginx-test bash
# Dans le container :
cd /usr/share/nginx/html
echo "<h1>Hello from Docker - Stéphane Nawrat</h1>" > index.html
exit
docker stop nginx-test
```

**Résultat :** Page Nginx modifiée en direct, changements visibles immédiatement.

**Observation :** `docker exec -it` permet d'accéder au shell du container. Modifications en direct possibles mais éphémères (perdues si container détruit). Comprends maintenant pourquoi les volumes sont nécessaires pour persister les données.

![Nginx Before](job04-nginx-before.png)
![Nginx After](job04-nginx-after.png)
![Nginx Commands](job04-nginx-commands.png)

---

## Job 05 — Nettoyage

**Commandes exécutées :**
```bash
docker stop $(docker ps -q)
docker rm mario-game nginx-test
docker system prune -f
docker ps -a
docker images
```

**Résultat :** Système Docker propre, aucune pollution du Mac.

**Observation :** `docker system prune` nettoie efficacement. Volumes préservés (Penpot intact). Bonne pratique pour maintenir le système propre après tests.

![Cleanup](job05-cleanup.png)

---



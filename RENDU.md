# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom : Kichenassamy Robin 
**Groupe : ING2-APP-RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > La commande affiche 3 noeuds. Les agents n'ont pas de rôles défini, et le server à un role control-plane qui herbege les composant pour piloter le cluster.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > docker ps montre les 4 conteneur dockers qui sont créer. k3d est un conteneur docker qui simule un cluster kubernetes.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > les objets kubernetes qui ont été crée sont service, deployment et replicaset.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Le pod se recréer car il est gérer par le controleur au dessus ce qui fait que le pod ce recréer avec un nouveau service, deployment et replicaset.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, le message Bienvenu n'a pas survécu, car le index.html n'est pas dans un volume persistent, le controleur recréer un index.html avec le message nginx de base.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Car le pod est reecréer avec une nouvelle adresse. la commande utilisé est lié un pod spécifique. Lorsqu'il est supprimé le lien est rompu.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >create créer la ressource maintenant alors que apply l'applique apres.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >sert a voir quelle pod recevera le service. si il ne correspond a aucun pod le service sera creer mais inaccessible.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
site-794fc7f664-lm7kt   0/1     RunContainerError   4 (44s ago)   2m9s    10.42.1.16   k3d-lab-agent-1    <none>           <none>
site-86f4b6bbd8-jvdqq   0/1     ErrImagePull        0             58s     10.42.2.8    k3d-lab-server-0   <none>           <none>
site-df5bdb995-2jjfq    1/1     Running             0             10m     10.42.0.7    k3d-lab-agent-0    <none>           <none>
site-df5bdb995-7twgc    1/1     Running             0             2m37s   10.42.2.6    k3d-lab-server-0   <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >le pod avait ce statut : ImagePullBackOff, la commande est kubernetes describe pod
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Oui car le nombre de réplica était à 3.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://shiny-goggles-r44r55p7rvv9hgg7-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...

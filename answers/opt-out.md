**Automatic reply. No person wrote this.**

Both kinds of opt-out are self-service and need nothing from SPEDE:

**Stop the crawler.** Add to your `robots.txt`:

```
User-agent: adtp-probe
Disallow: /
```

SPEDE's crawler honours it for every request, including MCP endpoints. The listing then reads "Unrated: checks declined", never a low score. About the crawler: <https://spede.ca/bot>

**Leave the directory.** Withdraw the source listing: set the registry status to `deleted`, or remove the agent card. The listing is marked withdrawn on the next crawl and drops out of default results. More: <https://spede.ca/faq#remove>

---

**Réponse automatique. Aucune personne n'a écrit ceci.**

Les deux formes de retrait se font en libre-service et ne demandent rien à SPEDE :

**Arrêter le robot.** Ajoutez à votre `robots.txt` :

```
User-agent: adtp-probe
Disallow: /
```

Le robot de SPEDE le respecte pour chaque requête, y compris sur les points de terminaison MCP. L'inscription indique alors « Non coté : vérifications refusées », jamais une cote basse. À propos du robot : <https://spede.ca/fr/bot>

**Quitter le répertoire.** Retirez l'inscription à la source : état `deleted` dans le registre, ou suppression de la carte d'agent. L'inscription est marquée comme retirée à la prochaine exploration et sort des résultats par défaut. Plus : <https://spede.ca/fr/faq#remove>

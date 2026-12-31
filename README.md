# SPEDE — contact

*English, then French. / Anglais, puis français.*

This is the public contact point for **[spede.ca](https://spede.ca/)**, a free directory of MCP servers, public APIs and AI agents. Open an issue here for:

- **Correction** — a listing shows something wrong or out of date.
- **Dispute** — you disagree with an Agent Credit Score or a "blocked" mark (scores are not published yet; disputes open with them).
- **Opt-out** — you want your listing removed, or the crawler (`ADTP-Probe`) to skip your servers. The fastest way is `robots.txt`: `User-agent: adtp-probe` / `Disallow: /` — see <https://spede.ca/bot>.
- **Privacy** — a question about what the directory keeps or shows. See <https://spede.ca/privacy>.

What to expect: a person reads every issue. There is no guaranteed response time yet; the dispute process and its timelines start when scores are published (see <https://spede.ca/score/dispute>). Issues are public: do not post secrets, private addresses or anything you would not put on a web page. To prove you control a listing, put a one-line file at `/.well-known/spede-claim.txt` on the listed domain or add a DNS TXT record — the issue form asks for that, never for a login.

This repository holds no code and runs nothing. Nothing on spede.ca is a personal address, and SPEDE never e-mails publishers.

---

# SPEDE — contact

Point de contact public de **[spede.ca](https://spede.ca/)**, répertoire gratuit de serveurs MCP, d'API publiques et d'agents d'IA. Ouvrez un billet (*issue*) ici pour :

- **Correction** — une inscription affiche quelque chose d'erroné ou de périmé.
- **Contestation** — vous contestez une cote de fiabilité d'agent ou une mention « bloqué » (aucune cote n'est publiée pour l'instant; les contestations ouvrent en même temps).
- **Retrait** — vous voulez retirer votre inscription, ou que le robot d'exploration (`ADTP-Probe`) ignore vos serveurs. Le plus rapide : `robots.txt` avec `User-agent: adtp-probe` / `Disallow: /` — voir <https://spede.ca/fr/bot>.
- **Confidentialité** — une question sur ce que le répertoire conserve ou affiche. Voir <https://spede.ca/fr/privacy>.

À quoi vous attendre : une personne lit chaque billet. Aucun délai de réponse n'est garanti pour l'instant; le processus de contestation et ses délais commencent avec la publication des cotes (voir <https://spede.ca/fr/score/dispute>). Les billets sont publics : n'y mettez ni secret, ni adresse privée, ni rien que vous ne publieriez pas sur une page web. Pour prouver que vous contrôlez une inscription, placez un fichier d'une ligne à `/.well-known/spede-claim.txt` sur le domaine inscrit ou ajoutez un enregistrement DNS TXT — le formulaire le demande, jamais un identifiant de connexion.

Ce dépôt ne contient aucun code et n'exécute rien. Rien sur spede.ca n'est une adresse personnelle, et SPEDE n'envoie jamais de courriel aux éditeurs.

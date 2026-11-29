# Check Leak

Tableau de bord français d'audit individuel, responsive et sans dépendances. Aucun serveur de collecte ni historique persistant.

## Démarrage

Ouvrir `index.html` sur un hébergement HTTPS. En local, `python -m http.server 8000` puis ouvrir `http://localhost:8000` (contexte sécurisé local). Pour GitHub Pages : Settings → Pages → Deploy from a branch → main / (root). L'activation de Pages n'est pas automatique.

## Fonctions

- Email : validation syntaxique locale, accès séparé aux notifications HIBP avec vérification par le service externe.
- Téléphone : contrôle de forme international, aucune recherche de titulaire ou de fuite.
- Mot de passe ancien ou candidat : contrôle Pwned Passwords par k-anonymat, SHA-1 local, cinq caractères de préfixe transmis, padding, timeout et gestion d'erreur. Aucun secret complet transmis. Ne pas saisir un secret actuellement utilisé.
- Checklist de remédiation, progression, export TXT sans coordonnées ni secrets, effacement de session.

## Architecture et limites

HTML/CSS/JS natifs, sans dépendance, base ou clé API. CSP restrictive sur les destinations réseau, pas de traceur. HTTPS requis pour Web Crypto. Le service externe reçoit les métadonnées réseau usuelles. La validation syntaxique ne confirme ni l'existence ni la propriété d'un identifiant. Aucune recherche de fuite email ou téléphone n'est effectuée automatiquement. Aucun profilage de tiers, annuaire inversé ou import de données brutes.

## Références

- https://haveibeenpwned.com/api/v3 — documentation Pwned Passwords et recherches autorisées
- https://www.cnil.fr/ — droits et protection des données
- https://www.cybermalveillance.gouv.fr/ — remédiation
- Le projet garinasset/leak-check a été examiné ; son schéma de données personnelles et son moteur de recherche n'ont pas été repris. Son dépôt ne fournit pas de corpus de fuites.

## Vérification manuelle avant publication

1. Ouvrir en HTTPS ; vérifier affichage mobile, clavier et labels.
2. Essayer des formats synthétiques (email exemple.invalid, numéro fictif) puis des valeurs invalides.
3. Vérifier un mot de passe de démonstration connu puis une valeur aléatoire ; vérifier la gestion du réseau hors ligne et l'effacement pendant une requête.
4. Cocher/décocher les mesures ; exporter et vérifier l'absence de données saisies ; effacer la session.

La présence de code dans GitHub ne prouve pas l'activation d'un hébergement ou l'exécution de ces tests.

## Version 1.1

Générateur de secrets local avec échantillonnage sans biais, longueur 16–64, affichage temporaire, copie facultative et contrôle Pwned Passwords. Les résultats positifs montrent le nombre d'occurrences. Guide de réponse aux incidents. Les requêtes obsolètes et redirections sont bloquées ; les champs sont effacés à la sortie de page. Le presse-papiers relève du système et n'est pas effacé automatiquement. Pas de service de recherche de personnes ni de stockage des identifiants.

## Version 1.2

Audit DNS public MX, SPF, DMARC et DS via Google Public DNS (HTTPS, consentement explicite et envoi du domaine seul, ECS désactivé). Contrôles indicatifs, aucun accès aux boîtes, aucune identification personnelle. Les résultats NXDOMAIN et les erreurs réseau ne doivent pas être interprétés comme une absence de fuite. Le module n'effectue pas de validation exhaustive de SPF, DMARC ou DNSSEC. HIBP assure séparément la vérification de propriété et la surveillance ; certaines fonctions exigent un abonnement. Sources : https://developers.google.com/speed/public-dns/docs/doh/json ; https://haveibeenpwned.com/Dashboard ; https://www.cert.cyber.gouv.fr/ ; https://www.cybermalveillance.gouv.fr/17cyber.

Validation de cette version : compilation syntaxique JavaScript réussie, dix scénarios synthétiques de validation/analyse DNS réussis. Pas de test navigateur complet ni de vérification réseau réelle à ce stade.

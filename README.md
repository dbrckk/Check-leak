# Check Leak — 1.0.0

Première version stable du périmètre d’audit individuel. Les versions de développement précédentes étaient étiquetées V1.1 et V1.2 ; la numérotation officielle commence à 1.0.0.

## Démarrage

Servir `index.html`, `app.js` et `style.css` ensemble en HTTPS. En local : `python -m http.server 8000`, puis `http://localhost:8000`. Aucun build, compte ni clé requis pour les contrôles intégrés.

## Fonctionnalités

- Validation syntaxique locale des emails et numéros (pas de vérification d’existence, d’identité, de fuite ou de propriétaire).
- Pwned Passwords : contrôle des anciens secrets et candidats par préfixe SHA-1 de cinq caractères, padding, délai maximal, annulation et refus des redirections. Ne jamais saisir de secret actuellement utilisé.
- Générateur local de secrets, 16–64 caractères, échantillonnage sans biais, copie facultative.
- Audit DNS public MX, SPF, DMARC, DS : consentement, requêtes Google Public DNS portant uniquement sur le nom de domaine, sans ECS. Résultats indicatifs, non exhaustifs.
- Liens HIBP pour la vérification d’adresse et la surveillance des domaines dont la propriété est confirmée chez le fournisseur ; abonnement potentiellement nécessaire.
- Checklist, export TXT sans coordonnées, export et lecture locale de rapports JSON chiffrés AES-256-GCM, PBKDF2-SHA-256 (600 000 itérations), sel aléatoire 128 bits, nonce aléatoire 96 bits et authentification du format. Aucun mécanisme de récupération de la phrase secrète.
- Guide d’incident et liens CERT-FR, CNIL, 17Cyber.

## Sécurité et limites

HTML/CSS/JS natifs, scripts et styles séparés, CSP restrictive sans unsafe-inline ni unsafe-eval, aucun stockage persistant ni collecte applicative. Les fournisseurs externes reçoivent les métadonnées réseau usuelles. Le presse-papiers relève du système. Les rapports chiffrés n’incluent ni identifiants ni secrets. Ne pas traiter une absence de résultat comme une garantie de sécurité. Aucun profilage de tiers, annuaire inversé ou corpus de données volées.

## Vérification

18 scénarios synthétiques sur DOM simulé réussis : saisies valides et invalides, progression, absence d’identifiants dans le rapport, DNS, rejet d’une enveloppe invalide, effacement et CSP. Compilation syntaxique JavaScript réussie. Ces contrôles ne remplacent pas un test navigateur réel, un test cryptographique complet ni une vérification des services externes.

## Références

- https://haveibeenpwned.com/api/v3
- https://developers.google.com/speed/public-dns/docs/doh/json
- https://www.cert.cyber.gouv.fr/
- https://www.cybermalveillance.gouv.fr/
- https://www.cnil.fr/
- garinasset/leak-check : examiné, non intégré ; aucun corpus de données personnelles repris.



# Analyse détaillée des technologies
## Synthèse de la Stack
```
[ Frontend PWA ]           Vue.js (Vite + Pinia) + Leaflet (Cartes)
        │  
        ▼ (REST / JSON + JWT)
[ Backend API ]            Spring Boot (Java 17/21) + Spring Security
         │
        ▼ (JDBC / JPA Hibernate)
[ Base de Données ]      MySQL 8.0 sur MariaDB
         │
[ Infrastructure ]             Docker (Conteneurisation) + GitLab CI/CD
```
Cette combinaison allie la rapidité d'exécution front-end (Vue.js pour une PWA réactive et simple à mettre en cache hors-ligne) à la rigueur logicielle back-end (Spring Boot et MySQL pour la robustesse des données et l'application stricte des Design Patterns).

## Justification
### Frontend : Vue.js vs React.js
| Critères  | Vue.js (avec Vite) | React.js (avec Vite / Next.js) |
| -: | :- | :- |
| **Intégration PWA & Offline** | **Excellent :** L'outillage (vite-plugin-pwa) est fluide et génère le Service Worker et le manifeste avec une configuration minimale. | **Très bonne :** Nécessite souvent un peu plus de configuration manuelle ou des dépendances tierces (ex: Workbox configuré sur-mesure). |
| **Courbe d'apprentissage & Vélocité Agile** | **Rapide :** La séparation claire template/script/style (Single File Components) facilite la répartition des tâches au sein d'une équipe. | **Moyenne :** Le paradigme JSX et la gestion fine des re-renders demandent une rigueur accrue pour éviter les fuites de performances. |
| **Gestion d'état global (Offline cache)** | **Très fluide :** Pinia offre une gestion de store typée, intuitive et facilement synchronisable avec IndexedDB. | **Très robuste :** Redux Toolkit ou TanStack Query sont puissants mais introduisent du code boilerplate plus lourd. |

**Le verdict pour le projet : Vue.js**  
Pourquoi ? Pour un projet où les délais sont rythmés par des sprints agiles, Vue.js offre un ratio vélocité/qualité optimal. Son écosystème avec Vite permet de configurer le mode hors-ligne (Service Worker + mise en cache des cartes et plannings) sans complexité accidentelle, tout en garantissant un code propre et maintenable.

### Backend : Java Spring Boot vs Node.js & Express.js
| Critères | Spring Boot (Java) | Node.js (Express.js) |
| -: | :- | :- |
| **Architecture & Bonnes Pratiques** | **Très structurée :** Impose naturellement une architecture en couches (Controller, Service, Repository, DTO), des interfaces et l'injection de dépendances. | **Très libre :** Flexible, mais le manque de cadre strict peut mener à du code spaghetti ou à des disparités de style selon les développeurs. |
| Typage & Fiabilité | **Typage fort (Java) :** Détecte la majorité des erreurs à la compilation, idéal pour sécuriser les calculs financiers (budget/caisse commune). | **Faible (JavaScript) :** à moins d'utiliser TypeScript. Les erreurs d'inattention peuvent survenir au moment de l'exécution. |
| **Homogénéité de la Stack** | Deux langages différents entre front et back (Java et JS/TS), demandant de la polyvalence. | Stack 100% JavaScript/TypeScript de bout en bout (partage potentiel de types et validation de schémas). |
| **Performance & I/O** | Modèle multithread robuste, un peu plus lourd au démarrage et en mémoire. | Modèle asynchrone non-bloquant (Event Loop), très léger et idéal pour le streaming de médias ou les websockets. |


**Le verdict pour le projet : Spring Boot**  
Pourquoi ? Le cahier des charges insiste sur la qualité du code et les bonnes pratiques d'ingénierie logicielle. Spring Boot impose un cadre industriel rigoureux (séparation nette des responsabilités, gestion stricte des entités pour le budget et la sécurité via Spring Security / JWT). C'est le choix le plus convaincant pour démontrer la maîtrise d'un cycle de développement logiciel complet.

### Base de données : MySQL (SQL) vs MongoDB (NoSQL)
| Critères | MySQL | MongoDB |
| -: | :- | :- |
| **Cohérence des données (Transactions ACID)** | **Totale :** Gestion irréprochable des clés étrangères, intégrité référentielle native. | **Éventuelle :** Moins adapté nativement aux calculs de dettes croisées complexes entre membres d'un groupe. |
| **Flexibilité des étapes du Road Trip** | **Rigide :** Une étape avec hôtel, une étape avec visite et une étape "trajet" nécessitent soit plusieurs tables reliées, soit des colonnes nullables. | **Maximale :** Chaque document d'étape peut avoir son propre schéma (notes libres, checklists, coordonnées, URLs d'images). |
| **Modélisation du voyage** | Nécessite des tables d'association (Utilisateurs←→Voyages ←→ Étapes ←→Dépenses). | Stocke un voyage complet sous forme de document JSON hiérarchique, très facile à requêter et à cacher en local. |

**Le verdict pour le projet : MySQL**  
Pourquoi ? Même si MongoDB séduit par sa souplesse pour les étapes, l'application comporte des relations fortes et critiques : gestion des rôles (qui a le droit de modifier le road trip), caisse commune (qui doit quoi à qui), et liste des amis notifiés pour les selfies. Une base relationnelle avec des contraintes d'intégrité strictes évite les incohérences de données, notamment lors des synchronisations hors-ligne où deux utilisateurs pourraient modifier des plannings simultanément.

### API de Géolocalisation & Cartographie : Mapbox vs OpenStreetMap (Nominatim)
| Critères | Mapbox API | OpenStreetMap (Nominatim / Leaflet) |
| -: | :- | :- |
| **Reverse Geocoding (Coordonnées $\rightarrow$ Nom de lieu)** | **Très précis et rapide :** Retourne des noms de lieux clairs et touristiques (ex: Château de Neuschwanstein). | **Variable :** Dépend des contributions communautaires, parfois verbeux ou imprécis selon les zones rurales. |
| **Coût & Quotas** | Modèle freemium (généreux au début, mais carte bancaire et facturation au-delà des quotas). | **100% gratuit et Open Source :** Idéal pour un projet universitaire, mais soumis à une limite stricte de débit (1 requête/seconde max pour Nominatim). |
| **Rendu cartographique PWA** | SDK vectoriel très fluide et interactif, rendu esthétique sur mobile et PC. | Excellente intégration avec la librairie Leaflet.js, très légère pour une PWA mobile. |

**Le verdict pour le projet : OpenStreetMap (Leaflet + Nominatim)**  
Pourquoi ? Dans le cadre d'une SAE, privilégier une solution open source sans risque de dépassement de facturation est un choix responsable. Pour la fonctionnalité du selfie quotidien (une requête par jour par voyageur), la limite de débit de Nominatim n'est absolument pas un problème, et la légèreté de la bibliothèque Leaflet sur mobile garantit une excellente fluidité dans la PWA.

## Assistant du tableau de bord

La cliente veut, sur le tableau de bord, un assistant qui répond à l'écrit comme à la voix à trois questions simples :

1. Ce qu'il reste à payer aujourd'hui.
2. La prochaine étape ou activité.
3. La route qui reste à faire aujourd'hui.

### Compréhension de la question : mots-clés dans le front

| Option étudiée | Points forts | Limites | Verdict |
| -: | :- | :- | :- |
| **A. Mots-clés dans le front (Vue)** | Réponse immédiate, gratuite, hors ligne, testable. Les données ne vont pas à une IA. | Ne comprend que les questions prévues. | **Retenue** |
| B. IA générative avec outils (API Claude appelée par Spring Boot) | Comprend des questions libres et rédige des réponses variées. | Envoie la question et des données à un service tiers. Coût à l'usage, clé à protéger, réponse parfois inexacte, besoin de réseau. | Écartée |
| C. Hybride (A, puis B si aucune intention n'est reconnue) | Exact et rapide sur les 3 questions prévues, et gère les questions hors champ. | Cumule les coûts et la complexité de A et B. Envoie les questions hors champ à un tiers. | Écartée |

**Le verdict pour le projet : A, les mots-clés dans le front**  
Pourquoi ?

- **Confidentialité :** la question et les données de budget ne quittent pas l'app et notre serveur. Aucune donnée personnelle n'est confiée à un service d'IA, donc pas de sous-traitant de plus à déclarer au titre du RGPD.
- **Juste par construction :** les questions demandées sont fermées. Une fois l'intention reconnue, la réponse est calculée à partir de nos données, sans risque d'erreur ou d'invention.
- **Sans coût ni clé :** pas d'abonnement, pas de facturation à l'usage, pas de clé secrète à protéger.
- **Rapide et hors ligne :** la réponse est immédiate. Le budget et la prochaine étape restent disponibles sans réseau, à partir des données déjà chargées, comme le reste de la PWA.
- **Testable :** une table de mots-clés et trois fonctions de calcul se couvrent par des tests unitaires classiques, avec des résultats reproductibles.

**Limite acceptée :** l'assistant ne comprend que les questions prévues. Une question hors champ reçoit la liste de ce qu'il sait faire, et les suggestions cliquables guident l'utilisateur.

**Évolution possible :** les trois fonctions de calcul (budget du jour, prochaine étape, route restante) pourraient plus tard servir d'outils à une IA (option C) sans être réécrites, si le projet obtient une clé et que la confidentialité est traitée.

**Sources :**

- CNIL, [Travailler avec un sous-traitant](https://www.cnil.fr/fr/sous-traitant) : un prestataire qui traite des données pour notre compte doit être encadré par un contrat (article 28 du RGPD).
- CNIL, [Déployer une IA générative](https://www.cnil.fr/fr/comment-deployer-une-ia-generative-la-cnil-apporte-de-premieres-precisions) : encadrer les usages, choisir un système sûr, et garder en tête que ces systèmes peuvent produire des résultats inexacts.
- CNIL, [Chatbots : les conseils de la CNIL](https://www.cnil.fr/fr/chatbots-les-conseils-de-la-cnil-pour-respecter-les-droits-des-personnes) : règles sur les cookies, la conservation, les décisions automatisées et les données sensibles.

**À noter :** ces sources justifient la prudence RGPD. Elles ne disent pas qu'une IA générative est interdite : elles demandent d'encadrer son usage.

### Voix : Web Speech API du navigateur

| Critères | Web Speech API (navigateur) | Service de transcription côté serveur (Whisper ou équivalent) |
| -: | :- | :- |
| **Coût** | **Nul :** intégré au navigateur. | **Variable :** gratuit si Whisper est hébergé par nous, mais il faut du serveur et du calcul. Payant à l'usage via une API externe. |
| **Données** | **Pas envoyé à notre serveur :** aucune donnée de plus chez nous. Mais le navigateur peut envoyer l'audio à un service de reconnaissance en ligne. | **À préciser :** reste chez nous si Whisper est hébergé par nous. Part chez un tiers si on passe par une API externe : sous-traitant à déclarer. |
| **Code à écrire** | **Aucun serveur :** `SpeechRecognition` et `speechSynthesis` en quelques lignes. | Un endpoint, un stockage temporaire et une gestion d'erreurs à ajouter. |
| **Compatibilité** | **Inégale :** Chrome, Edge et Safari (souvent avec le préfixe `webkit`). Firefox ordinateur depuis la version 160 (novembre 2026), en local. Firefox Android non supporté. | Identique partout si hébergé par nous, mais dépend du réseau et du serveur. |

**Le verdict pour le projet : Web Speech API**  
Pourquoi ? Reconnaissance (`SpeechRecognition`) pour poser la question, synthèse (`speechSynthesis`) pour lire la réponse. C'est intégré au navigateur, gratuit, sans dépendance ni serveur à ajouter.

**Écartée :** un service de transcription (Whisper ou équivalent) appelé par le backend. S'il est hébergé par nous, il ajoute du serveur et du calcul. S'il passe par une API externe, il est payant et envoie l'audio à un tiers.

**Limites acceptées :**

- Chaque navigateur choisit comment il transcrit la voix. Chrome, Edge et Safari peuvent passer par un service de reconnaissance en ligne. Firefox 160 sur ordinateur traite la voix en local. C'est dit à l'utilisateur au premier usage du micro : « La voix passe par le service de reconnaissance de ton navigateur. »
- Si le navigateur ne sait pas reconnaître la voix, le bouton Micro est grisé.
- Le texte reste le mode par défaut. La voix est un plus, pas un passage obligé.
- La synthèse vocale fonctionne en général avec le moteur vocal du système, sur les navigateurs courants.

**Sources :**

- MDN, [SpeechRecognition](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition) : interface de reconnaissance vocale.
- MDN, [SpeechSynthesis](https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis) : interface de synthèse vocale.
- MDN, [Using the Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API/Using_the_Web_Speech_API) : exemples et limites par navigateur.
- MDN, [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) : compatibilité des navigateurs.
- Can I use, [Speech Recognition API](https://caniuse.com/speech-recognition) : compatibilité de `SpeechRecognition` par navigateur.

### Route restante : géolocalisation et itinéraire Google Maps

| Critères | Position réelle + itinéraire Google Maps | Estimation à partir des seules étapes prévues |
| -: | :- | :- |
| **Justesse de la distance** | **Bonne :** part de l'endroit où se trouve réellement le voyageur. | **Approximative :** suppose que le voyageur est sur la dernière étape prévue. |
| **Cohérence avec le reste de l'app** | **Totale :** distance identique à celle que l'utilisateur verra ensuite dans Maps. | Aucun lien avec le guidage existant. |
| **Hors ligne** | Non : du réseau, et l'assistant le dit. | Oui, mais avec une distance fausse. |
| **Coût et clé** | Clé API Google, gardée côté serveur, appelée par Spring Boot. | Aucun. |

**Le verdict pour le projet : `navigator.geolocation` + itinéraire Google Maps via Spring Boot**  
Pourquoi ?

- **Position :** API de géolocalisation du navigateur, avec l'accord de l'utilisateur, comme le demande déjà notre page RGPD.
- **Itinéraire :** calcul Google Maps (Routes API) depuis la position, par les étapes restantes du jour, jusqu'à l'hébergement du soir.
- **Cohérence :** l'app guide déjà le voyageur avec Google Maps (« Y aller », mode navigation). La distance annoncée par l'assistant correspond donc à celle que l'utilisateur verra ensuite dans Maps.

**Écartée :** une estimation à partir des seules étapes prévues, sans GPS. Elle est plus simple et marche hors ligne, mais ignore l'endroit où se trouve réellement le voyageur.

**Limites acceptées :**

- La position est envoyée à Google pour le calcul. C'est cohérent avec l'usage de Google Maps déjà fait par l'app.
- Il faut du réseau, sinon l'assistant le dit.
- Il faut une clé API Google, gardée côté serveur et appelée par Spring Boot, jamais exposée dans le front.

**Sources :**

- MDN, [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) : `navigator.geolocation`, accord de l'utilisateur.
- W3C, [Geolocation API Specification](https://www.w3.org/TR/geolocation/) : spécification W3C et règle de consentement.
- Google Maps Platform, [Routes API](https://developers.google.com/maps/documentation/routes) : calcul d'itinéraire.
- Google Maps Platform, [Security guidance](https://developers.google.com/maps/api-security-best-practices) : les clés d'API web restent un secret partagé entre le serveur et Google, jamais dans le code du navigateur.
- Google Maps Platform, [Tarifs Google Maps Platform](https://developers.google.com/maps/billing-and-pricing/pricing#routes) : 10 000 requêtes d'itinéraire gratuites par mois pour l'offre Compute Routes Essentials, puis 5 $ pour 1 000.

**Articulation avec Leaflet :** les deux outils ne font pas la même chose. Leaflet et OpenStreetMap affichent la carte et donnent le nom du lieu du selfie. Google Maps calcule l'itinéraire et ouvre la navigation. La clé Google ne sort pas du serveur.

### Ce qui n'est pas stocké

La conversation n'est ni enregistrée en base ni conservée dans le navigateur : elle est effacée à la fermeture de l'assistant. Il n'y a donc aucune nouvelle donnée personnelle à stocker, ni table MySQL à ajouter.

### Récapitulatif du chatbot

| Besoin | Techno | Raison principale |
| -: | :- | :- |
| Comprendre la question | Mots-clés dans le front (Vue) | Confidentialité, exactitude, coût nul |
| Écouter | Web Speech API, `SpeechRecognition` | Intégrée au navigateur, gratuite |
| Répondre à voix haute | Web Speech API, `speechSynthesis` | Locale, gratuite |
| Position | `navigator.geolocation` | Standard du navigateur |
| Route restante | Itinéraire Google Maps via Spring Boot | Cohérent avec le guidage existant, clé protégée |
| Données de réponse | Endpoints Spring Boot existants + MySQL | Rien de nouveau à stocker |

### Exemples réels liés aux justifications

Ce tableau relie chaque justification à un exemple réel. La dernière colonne dit ce que l'exemple ne prouve pas.

| Justification | Exemple d'application | Comment ça marche | Limite de l'exemple |
| -: | :- | :- | :- |
| **Confidentialité** (pas de données à un service d'IA) | SNCF Connect & Tech, Tock | Tock est open source (Apache-2.0). SNCF indique qu'il donne la maîtrise de « où vont les données, quels serveurs ou LLM utiliser ». Il peut être installé sur ses propres serveurs (Docker, Kubernetes). | Tock reste côté serveur. Notre choix garde les données dans le navigateur. |
| **Juste par construction** (réponses calculées) | KLM, BlueBot BB | Dialogflow reconnaît l'intention. Le bot est relié au CRM de KLM pour la réservation et utilise la météo pour le service de valise. | Le bot peut passer à un humain. Notre choix calcule la réponse à partir de nos données. |
| **Sans coût ni clé** | PocketPal AI | Application open source (MIT) qui exécute les modèles sur le téléphone, sans service cloud ni API payante. | Il faut télécharger un modèle et utiliser le calcul du téléphone. Notre choix n'utilise pas de modèle. |
| **Rapide et hors ligne** | Klarna (rapidité) ; PocketPal AI (hors ligne) | Klarna : résolution en moins de 2 min contre 11 min avant. PocketPal AI : fonctionne sans internet après le téléchargement du modèle, les données restent sur le téléphone. | Klarna dépend d'OpenAI, un service tiers. PocketPal utilise un modèle lourd. Notre choix répond à partir de données déjà chargées. |
| **Testable** | Intercom Fin | Intercom propose des tests par lots, une notation des réponses et une inspection des sources avant la mise en ligne. | Ce sont des tests de réponses IA, pas des tests unitaires. |
| **Limite acceptée** (questions prévues) | KLM, BlueBot BB | Bot à intentions Dialogflow pour réserver et préparer une valise. Si le bot ne sait pas répondre, un agent humain prend le relais via le CRM. | Notre assistant n'a pas d'agent humain. Il affiche la liste de ce qu'il sait faire. |
| **Évolution possible** (outils à une IA) | SNCF Connect & Tech, Tock | SNCF a intégré l'IA générative dans son chatbot public via Tock. La source parle de « combiner les technologies » pour « garder le contrôle sur certaines réponses sans risques d'hallucinations ». | Le projet n'a aujourd'hui ni clé ni budget pour un LLM. |
| **Voix** (Web Speech API gratuite et intégrée) | Azure Search OpenAI Demo (Microsoft) | Microsoft propose l'entrée et la sortie vocales avec `SpeechRecognition` et `SpeechSynthesis` du navigateur, ou avec Azure Speech. Il indique que les API du navigateur sont gratuites et disponibles sur la plupart des navigateurs. | Les API du navigateur sont moins puissantes que le cloud et ne marchent pas sur tous les couples navigateur/système. |
| **Route** (position avec accord + cohérence avec Google Maps) | Clatri | Clatri affiche un itinéraire dans le chat et ouvre Google Maps pour naviguer. Il utilise la position seulement quand l'utilisateur la partage pour une durée choisie, et ne la stocke pas. | Clatri est une application de voyage. Notre projet garde l'appel côté Spring Boot avec la Routes API. |

**Sources :**

- SNCF Numérique, [Tock, la plateforme conversationnelle créée par SNCF Connect & Tech](https://numerique.sncf.com/actualites/tock-la-plateforme-conversationnelle-creee-par-sncf-connect-tech-seduit-de-plus-en-plus-a-lere-de-lia-generative) : maîtrise des données et des serveurs, IA générative et technologies traditionnelles.
- Tock, [dépôt GitHub](https://github.com/theopenconversationkit/tock) : licence Apache-2.0, déploiement dans le cloud ou sur site, histoires déterministes et RAG.
- Google Cloud, [KLM builds booking and packing bot 'BB' with Dialogflow](https://docs.cloud.google.com/dialogflow/docs/case-studies/klm) : NLU Dialogflow, CRM, réservation, météo et transfert à un agent humain.
- PocketPal AI, [dépôt GitHub](https://github.com/a-ghorbani/pocketpal-ai) : licence MIT, traitement sur le téléphone, fonctionnement sans internet.
- Klarna, [Klarna AI assistant handles two-thirds of customer service chats in its first month](https://www.klarna.com/international/press/klarna-ai-assistant-handles-two-thirds-of-customer-service-chats-in-its-first-month) : assistant OpenAI, moins de 2 min contre 11 min.
- Intercom, [Fin AI Agent explained](https://www.intercom.com/help/en/articles/7120684-fin-ai-agent-explained) : tests par lots, notation des réponses et inspection des sources.
- Microsoft Community Hub, [Add speech input & output to your app with the free browser APIs](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/add-speech-input--output-to-your-app-with-the-free-browser-apis/4358834) : `SpeechRecognition` et `SpeechSynthesis` dans le navigateur, limites et option cloud Azure Speech.
- Clatri, [Maps and places](https://docs.clatri.com/en/space/maps) : itinéraire dans le chat, lien vers Google Maps, position partagée seulement avec accord et non stockée.

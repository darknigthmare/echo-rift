# ECHO RIFT — Bible du jeu

Version documentaire 1.0 · 13 décembre 2026.

> Cette bible consolide le concept et les règles décrits par les sources citées. Une fonction documentée n’est pas une nouvelle validation en jeu. Les pistes ajoutées pour la production sont signalées comme propositions ou critères.

## 1. Vision et identité

Transformer le blind test en aventure de science-fiction : les sons deviennent des échos à identifier, les réponses des choix de portail, et la progression une reconquête d’archives. L’expérience doit rester compréhensible comme un jeu d’écoute tout en proposant une campagne, des pouvoirs et un univers de présentation propre. [S1]

ECHO RIFT est distinct d’ECHObound, le RPG de créatures et de reconstruction de cité. Le présent document repose sur l’archive utilisateur importée et le README courant ; il consolide ce concept sans fabriquer une autre campagne ou un service connecté. [S2]

Le brief du 22 août 2026 demande un blind test **de musiques, voix et bruitages**, où répondre peut passer par un déplacement vers un portail ou un objet, avec course et stratégie. La proposition narrative associée évoque l’Archive des Échos, l’IA ARIA, les Récupérateurs et le Parasite. Ce cadre historique doit être relié aux scènes réellement présentes avant d’annoncer une histoire complète. Les modes Coopération et League proposés à cette étape ne sont pas assimilés aux modes locaux livrés.

## 2. Piliers

**Reconnaissance sonore.** Le joueur écoute réellement avant de répondre ; la présentation ne révèle pas involontairement la solution.

**Risque et rapidité.** Répondre vite rapporte, mais le doute permet un choix de module ou une écoute plus attentive.

**Variété de manches.** Chaque transformation doit changer une compétence sollicitée sans rendre le son inexploitable.

**Jeu entre proches.** Les modes locaux doivent préserver l’équité des réponses et l’accessibilité des commandes.

**Bibliothèque personnelle.** L’Atelier autorise l’usage de ses propres pistes tout en conservant une base originale autonome.

## 3. Boucle de partie

Choisir mode et paramètres, écouter un écho, identifier la famille ou le morceau demandé, sélectionner une réponse, voir la révélation et le bilan, puis enchaîner vers la manche suivante. Les séries, la rapidité et les modules modifient la prise de risque ; la fin de partie enregistre résultats et découvertes.

Le socle contient **72 échos originaux**, dont 60 compositions et 12 bruitages, répartis en onze familles : arcade, horreur, science-fiction, fantasy, cyber, industriel, abysses, désert, onirique, mystère et bruits iconiques. [S1]

## 4. Modes et rythme

| Mode | Fonction |
|---|---|
| Course solo | Score, rapidité, séries et progression |
| Party local, 2 à 4 joueurs | Confrontation d’écoute sur le même appareil |
| Faille infinie | Endurance avec trois vies |
| Archive Run | Campagne en cinq secteurs, étoiles et boss final |
| Musée sonore | Entraînement, recherche et filtres |
| Atelier | Import et préparation des pistes personnelles |

La campagne doit montrer un progrès dans la maîtrise. Le Musée permet de revoir les sons sans pression. Le mode infini doit présenter clairement le coût d’une erreur et sa fin ; il n’efface pas les découvertes acquises.

## 5. Types de manche et modules

Les cinq types documentés sont **classique**, **univers sonore**, **éclair**, **fracture** et **mémoire**. Leur règle et leur attente doivent être annoncées avant l’écoute. Une manche mémoire évalue une mémorisation ; une fracture modifie la reconnaissance ; une manche éclair intensifie le temps de décision. Le détail de chaque barème reste dans les règles exécutées, sans coefficient inventé ici.

Les quatre Modules de Résonance sont **Analyse**, **Amplificateur**, **Bouclier** et **Boucle**. Leur intérêt est de donner un choix avant une réponse : rechercher de l’information, viser un gain ou protéger une tentative. Toute évolution doit préciser coût, durée, cumul et interaction avec le score.

## 6. Réponses locales et équité

En Party, les joueurs possèdent des commandes distinctes. Sur tactile, le joueur sélectionné répond sans exposer son choix avant la révélation. Les autres réponses restent protégées. Changer de périphérique ne crée pas une seconde participation.

Le résultat distingue victoire, défaite, secteur non stabilisé et erreur audio. Une ressource non décodable ou une sortie audio indisponible ne doit pas retirer une vie comme si le joueur s’était trompé. [S1]

## 7. Progression et collection

Niveaux, scores, succès, découvertes, réglages et campagne sont sauvegardés localement. Les étoiles servent à mesurer la réussite d’un secteur. Les sons découverts ont une utilité dans le Musée et donnent une mémoire à la progression.

**Proposition de production :** relier les nouveaux secteurs à une compétence d’écoute identifiable — timbre, rythme, contour, mémoire ou reconnaissance sous altération — avant d’augmenter seulement la vitesse.

## 8. Atelier et données personnelles

Les fichiers audio restent dans IndexedDB sur l’appareil. Quatre pistes distinctes sont nécessaires pour générer une partie ; titre et artiste peuvent être corrigés. L’export de l’Atelier contient les métadonnées et ne recopie pas les fichiers audio. [S1]

L’interface doit rendre cette distinction visible : exporter un catalogue n’est pas déplacer les sons. Une piste manquante doit être signalée avant de lancer une manche, sans faux chargement réussi.

## 9. Présentation et audio

La direction SF exprime les portails, la résonance et les archives. Le visualiseur et les effets accompagnent l’écoute mais ne remplacent pas le son. Réduction des mouvements et contraste renforcé préservent les indications utiles.

Les compositions intégrées et les effets sont originaux. Les sons personnels restent séparés de ce catalogue. Le mixage doit garder l’extrait identifiable, même lorsque l’interface ajoute un signal de score ou de compte à rebours.

## 10. Continuité et production

La reprise versionnée conserve une partie interrompue. Le fonctionnement hors ligne et l’absence de service distant nécessaire font partie du socle. Le domaine de production indiqué dans le README est un état d’hébergement, pas une règle de conception.

| Priorité | Résultat à préserver ou compléter |
|---|---|
| P0 | Une manche ne commence que si son audio est exploitable |
| P0 | Réponse, révélation et récompense sont enregistrées une fois |
| P1 | Équité du Party avec clavier, manette et tactile |
| P1 | Continuité de campagne et Atelier après rechargement |
| P2 | Variantes sonores qui ajoutent une compétence d’écoute |

## Sources

- **[S1]** [README courant](https://github.com/darknigthmare/echo-rift/blob/main/README.md).
- **[S2]** [Provenance de l’archive utilisateur](https://github.com/darknigthmare/echo-rift/blob/main/SOURCE_PROVENANCE.md).
- Brief du 22 août 2026 et proposition associée ; les modes envisagés sont distingués des modes de la version actuelle.

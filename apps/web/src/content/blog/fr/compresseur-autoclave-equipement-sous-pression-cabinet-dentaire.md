---
title: "Le compresseur et l'autoclave du cabinet : lequel est un équipement sous pression"
description: "Deux nombres décident : 200 bar.litres pour la cuve du compresseur, 25 litres pour le stérilisateur. Ce qu'il faut déclarer, inspecter et requalifier, et ce qui ne l'est pas."
pubDate: 2026-12-15
tags: [equipement-sous-pression, compresseur, autoclave, maintenance, reglementation, organisation-cabinet]
---

La cuve de votre compresseur est presque toujours dans le régime de suivi en service des équipements sous pression, et la chambre de votre autoclave presque jamais. Deux nombres suffisent à trancher : **200 bar.litres** pour la cuve, avec une pression maximale admissible supérieure à 4 bar, et **25 litres de volume** pour le stérilisateur. Et dans les deux cas, aucune déclaration de mise en service n'est due : les seuils de la déclaration sont cinquante fois plus hauts que ce qu'un cabinet installe.

Ce qui reste, pour la cuve, est une inspection périodique tous les quatre ans au plus et une requalification périodique tous les dix ans.

> **La fiche de l'Ordre sur les compresseurs date de juin 2019 et ses textes de référence sont abrogés.** Elle cite le décret 99-1046 et l'arrêté du 15 mars 2000, remplacés par l'arrêté du 20 novembre 2017 en vigueur depuis le 1er janvier 2018, et elle annonce une périodicité d'inspection « tous les quarante mois » qui n'existe plus sous cette forme. Tout ce qui suit vient du code de l'environnement et de l'arrêté de 2017 eux-mêmes.

## Les deux calculs, dans l'ordre

Le champ du suivi en service est fixé par l'article R. 557-14-1 du code de l'environnement. Il liste six catégories, et un cabinet dentaire n'en croise que deux : les récipients de gaz du groupe 2 et les générateurs de vapeur.

L'air comprimé est un gaz du groupe 2, puisque le groupe 2 est « constitué des autres substances et de mélanges », tout ce qui n'est pas classé dangereux au sens du règlement CLP. La cuve du compresseur se lit donc sur la deuxième ligne.

- **Pour la cuve du compresseur**, le point 2° retient les récipients « dont le produit PS x V de la pression maximale admissible PS par le volume V est supérieur à 200 bars. litres », et il en excepte ceux « dont la pression maximale admissible est au plus égale à (…) 4 bars pour les autres récipients ». Les deux conditions comptent : au-dessus de 200 bar.litres **et** au-dessus de 4 bar.
- **Pour le stérilisateur**, le point 4° est d'une brièveté inhabituelle : « Les générateurs de vapeur dont le volume V est supérieur à 25 litres ». Pas de produit à calculer, pas de seuil de pression, un volume et c'est tout.

La pression à prendre est la pression maximale admissible (PS) portée sur la plaque, pas la pression de service ni la pression de coupure du pressostat. Ce sont trois nombres différents sur la même machine, et seul le premier figure dans le texte.

| Appareil | PS × V | Suivi en service |
|---|---|---|
| Cuve de 24 l à 8 bar | 192 bar.litres | ✗ Non, sous le seuil |
| Cuve de 24 l à 10 bar | 240 bar.litres | ✓ Oui |
| Cuve de 50 l à 8 bar | 400 bar.litres | ✓ Oui |
| Cuve de 90 l à 10 bar | 900 bar.litres | ✓ Oui |
| Chambre de 18 l | volume ≤ 25 l | ✗ Non, sous le seuil |
| Chambre de 28 l | volume > 25 l | ✓ Oui |

Les quatre premières lignes sont une multiplication, pas une interprétation : relevez PS et V sur la plaque et faites le produit. C'est la raison pour laquelle deux cabinets équipés du même modèle de compresseur, l'un avec une cuve de 24 litres et l'autre de 50, n'ont pas les mêmes obligations.

![Vue semaine de l'agenda d'un cabinet dentaire avec les rendez-vous par fauteuil](/screenshots/schedule-week.png)

*La vue semaine d'un agenda de cabinet. Une échéance d'inspection tombe quatre ans après la précédente, ce qui est exactement la durée au bout de laquelle plus personne ne se souvient d'une note prise à part.*

## Pourquoi l'autoclave est bien un générateur de vapeur

C'est le point qui surprend, et il vaut la peine d'être lu dans le texte plutôt que deviné. La définition du code retient comme générateur de vapeur tout équipement « dans lequel de l'énergie thermique est apportée à un fluide, en vue de l'utilisation extérieure de l'énergie et éventuellement du fluide lui-même, lorsque sa température maximale admissible excède 110° C ».

Un autoclave de cabinet n'utilise pas sa vapeur à l'extérieur, donc cette première branche ne le vise pas. Mais la définition en ajoute une seconde, et elle le vise directement : « Est également considéré comme générateur de vapeur tout équipement (…) comportant une ou plusieurs enceintes fermées, dans lesquels de l'eau est portée à une température supérieure à 110° C sans que le fluide ne fasse l'objet d'une utilisation extérieure. »

Un cycle à 134 °C dans une chambre fermée, c'est précisément cela. Votre stérilisateur est donc un générateur de vapeur au sens du code de l'environnement, et c'est le seuil de 25 litres qui le fait sortir du régime, pas sa nature.

> **Une question à poser au fabricant plutôt qu'à trancher soi-même.** La définition prévoit qu'un équipement n'est pas un générateur de vapeur « si l'énergie qu'ils reçoivent est apportée directement ou indirectement par un fluide provenant lui-même d'un générateur de vapeur ». Sur un appareil dont la chambre est alimentée par un générateur séparé, la chambre change donc de qualification, et avec elle la ligne du R. 557-14-1 qui s'applique. Demandez au fabricant ou à la personne compétente de qualifier l'appareil par écrit au lieu de supposer.

Deux précisions qui évitent de s'inquiéter pour rien. Un autoclave à fermeture autoclave n'est pas un « appareil à couvercle amovible à fermeture rapide » : la définition de cette catégorie, qui serait beaucoup plus lourde, exclut expressément le « dispositif à fermeture autoclave ». Et la cuve d'un compresseur dentaire relève le plus souvent de la catégorie des récipients à pression simples, dont l'exemple officiel donné par l'administration est littéralement la « cuve de compresseur d'air ». Les deux régimes de suivi se lisent au même endroit, le R. 557-14-1 visant les équipements sous pression et les récipients à pression simples dans la même phrase.

## La déclaration de mise en service ne vous concerne pas

C'est la correction la plus utile de cet article, parce qu'elle supprime une démarche et non l'inverse. L'article 7 de l'arrêté du 20 novembre 2017 fixe qui doit déclarer, et les seuils sont d'un autre ordre de grandeur :

- **Récipients sous pression de gaz** : PS supérieure à 4 bar **et** produit PS × V supérieur à **10 000 bar.l**. Une cuve de 50 litres à 10 bar en est à 400.
- **Générateurs de vapeur** : PS supérieure à 32 bar, ou volume supérieur à **2 400 l**, ou produit PS.V excédant 6 000 bar. Une chambre de 22 litres à 2,5 bar en est très loin.
- **Appareils à couvercle amovible à fermeture rapide fixes**, sans seuil. D'où l'intérêt de la précision ci-dessus sur la fermeture autoclave.

Donc pas de déclaration, et par voie de conséquence pas de contrôle de mise en service non plus, puisque celui-ci est « requis pour tout ESP soumis à DMS ». Si vous cherchez l'adresse de la DRIRE que mentionne la fiche de l'Ordre, elle n'existe plus : la déclaration, quand elle est due, passe aujourd'hui par le téléservice `lune.application.developpement-durable.gouv.fr`, nommément désigné par l'article 9 de l'arrêté.

| Opération | Échéance maximale | Réalisée par |
|---|---|---|
| Déclaration de mise en service | ✗ Non due sous les seuils de l'article 7 | L'exploitant, par téléservice |
| Contrôle de mise en service | ✗ Non dû si la déclaration ne l'est pas | Personne compétente, ou organisme habilité |
| Inspection périodique, cuve de compresseur | 4 ans | Personne compétente désignée par l'exploitant |
| Première inspection après mise en service | 3 ans | Personne compétente désignée par l'exploitant |
| Inspection périodique, générateur de vapeur | 2 ans | ~ Selon la présence humaine permanente |
| Requalification périodique | 10 ans | ✓ Organisme habilité, obligatoirement |

L'inspection périodique d'une cuve de compresseur se fait « sous la responsabilité de l'exploitant, par une personne compétente désignée à cet effet », que l'arrêté définit comme la personne apte à reconnaître les défauts et à en apprécier la gravité. Ce n'est pas nécessairement un organisme extérieur, et l'autorité administrative peut la récuser.

La requalification, elle, ne se délègue pas : les opérations « sont effectuées sous la responsabilité d'un organisme habilité », et elles comprennent dans cet ordre la vérification des documents, une inspection, une épreuve hydraulique à 120 % de la PS au moins, puis la vérification des accessoires de sécurité. Elle se solde par la date apposée sur l'appareil, suivie de la marque dite à « tête de cheval », et par une attestation. Exploiter un appareil soumis à requalification sans attestation valide est interdit.

## Les quarante mois, et d'où vient ce nombre

L'intervalle de quarante mois que cite la fiche de l'Ordre, et que ce site a lui-même repris dans son article sur le registre de maintenance, n'est pas une invention : c'est la périodicité de l'arrêté du 15 mars 2000, abrogé. L'article 15 de l'arrêté de 2017 fixe désormais, pour les récipients hors tuyauteries, « la période maximale entre les inspections périodiques (…) au maximum à 4 ans ».

Le nombre survit à un seul endroit, et ce n'est pas celui-là. La première inspection suivant la mise en service est plafonnée à 3 ans, et « le délai maximal de 3 ans est porté à 40 mois pour les équipements dont la déclaration de mise en service a été réalisée avant l'entrée en vigueur du présent arrêté ». C'est une disposition transitoire pour du matériel déclaré avant 2018, pas une périodicité courante. Un cabinet qui règle ses inspections sur quarante mois aujourd'hui dépasse le plafond de quatre ans à la troisième échéance.

Deux autres détails de l'article 15 et 16 valent d'être connus. Ce plafond de 3 ans pour la première inspection ne s'applique pas aux équipements ayant fait l'objet d'un contrôle de mise en service conforme, « que ce contrôle soit ou non obligatoire ». Et l'inspection d'un récipient comprend une vérification intérieure, sauf « si la précédente vérification intérieure a eu lieu moins de deux ans auparavant ».

## Ce qu'il faut monter, et dans quel ordre

1. **Relevez PS et V sur la plaque** de la cuve du compresseur et sur celle de l'autoclave. Prenez-les en photo : ces deux nombres commandent tout le reste et la plaque devient illisible avec les années.
2. **Faites les deux calculs.** PS × V contre 200 bar.litres pour la cuve, volume contre 25 litres pour la chambre. Notez le résultat par écrit, parce que c'est la réponse que vous redonnerez à chaque contrôle.
3. **Ouvrez le dossier d'exploitation** si la cuve est dans le champ. L'article 6 en fixe le contenu : la notice d'instructions ou l'état descriptif, l'identification des accessoires de sécurité et leurs paramètres de réglage, un registre de toutes les opérations datées, et les attestations correspondantes.
4. **Tenez la liste exigée par le III de l'article 6.** Elle indique, pour chaque récipient fixe et chaque générateur de vapeur, « le type, le régime de surveillance, les dates de réalisation de la dernière et de la prochaine inspection et de la dernière et de la prochaine requalification périodique ».
5. **Désignez la personne compétente** pour l'inspection périodique, par écrit, et vérifiez qu'elle a de quoi reconnaître les défauts sur ce type d'appareil.
6. **Posez les deux prochaines échéances dans l'agenda du cabinet.** Quatre ans et dix ans sont des horizons qu'aucune mémoire ne tient.

Un point que l'article 6 règle et qui se perd souvent lors d'une cession : le dossier d'exploitation « est transmis au nouvel exploitant lors d'un changement de site ou de propriétaire ». Il fait donc partie de ce qui se vend avec le cabinet.

> **Le mode « avec plan d'inspection » n'est pas ouvert.** L'arrêté prévoit deux façons de suivre un équipement, avec ou sans plan d'inspection, mais l'administration précise que la première n'est pas utilisable tant qu'aucun guide d'élaboration n'a été approuvé par le ministère. Un cabinet dentaire est donc dans le régime « sans plan d'inspection », celui des articles 14 à 25, et n'a pas de choix à faire.

![Écran des rapports d'un logiciel de gestion de cabinet dentaire](/screenshots/reports.png)

*L'écran des rapports. Le jour d'un contrôle, la question n'est pas de savoir si les documents existent, mais combien de temps il faut pour les sortir.*

Ceci n'est pas un conseil juridique. C'est le contenu des textes cités en fin d'article, consultés le 15 décembre 2026, et la qualification d'un appareil donné revient à la personne compétente et à son fabricant.

## Là où un logiciel sert, et là où il ne sert à rien

La liste du III de l'article 6 demande, par équipement, la date de la dernière et de la prochaine inspection et de la dernière et de la prochaine requalification. Ce sont quatre dates par machine, dont deux dans le futur, à des horizons de quatre et dix ans.

[Dentalpin](/fr/tarifs/) n'a pas de module d'inventaire des dispositifs aujourd'hui, et la fiche de chaque appareil restera donc dans votre tableur ou dans votre dossier d'exploitation. Ce qu'un agenda partagé règle, c'est la seule partie que le tableur rate : une échéance posée dans le calendrier que l'équipe ouvre chaque matin se rappelle d'elle-même, là où une colonne « prochaine inspection » dans un fichier ne prévient personne.

## Sources

- Code de l'environnement, article R. 557-14-1, champ du suivi en service, points 2° (récipients de gaz du groupe 2, seuil de 200 bar.litres et exclusion à 4 bar) et 4° (générateurs de vapeur de plus de 25 litres), texte créé par le décret n° 2016-1925 du 28 décembre 2016 : [aida.ineris.fr](https://aida.ineris.fr/reglementation/decret-ndeg-2016-1925-281216-relatif-suivi-service-appareils-a-pression) (consulté le 15 décembre 2026)
- Code de l'environnement, articles R. 557-9-1 (définitions de « générateur de vapeur » et d'« appareil à couvercle amovible à fermeture rapide »), R. 557-9-3 (groupes de fluides) et R. 557-10-1 (récipients à pression simples), republication consolidée INERIS : [aida.ineris.fr](https://aida.ineris.fr/reglementation/livre-v-prevention-pollutions-risques-nuisances-titre-v-dispositions-particulieres-a) (consulté le 15 décembre 2026)
- Arrêté du 20 novembre 2017 relatif au suivi en service des équipements sous pression et des récipients à pression simples, articles 2 (personne compétente, inspection et requalification périodiques), 6 (dossier d'exploitation et liste des équipements), 7 (seuils de déclaration et de contrôle de mise en service), 9 (téléservice), 15 et 16 (périodicités et contenu de l'inspection), 17 (qui réalise l'inspection), 18 (échéance de requalification), 19 à 25 (requalification, épreuve hydraulique, attestation) : [aida.ineris.fr](https://aida.ineris.fr/reglementation/arrete-201117-relatif-suivi-service-equipements-sous-pression-recipients-a-pression) (consulté le 15 décembre 2026)
- DREAL Bourgogne-Franche-Comté, plaquette *Les équipements sous pression* (2022), définition du récipient à pression simple, exemple de la cuve de compresseur d'air, et indisponibilité du mode « avec plan d'inspection » : [bourgogne-franche-comte.developpement-durable.gouv.fr](https://www.bourgogne-franche-comte.developpement-durable.gouv.fr/IMG/pdf/plaquette_esp_dreal_2022_cle52fe11.pdf) (consulté le 15 décembre 2026)
- Ordre national des chirurgiens-dentistes, *Matériel dentaire et obligations : compresseurs et obligations* (V.21 juin 2019), fiche citée ici pour ce qu'elle dit et pour ses références abrogées : [ordre-chirurgiens-dentistes.fr](https://www.ordre-chirurgiens-dentistes.fr/download/53645) (consulté le 15 décembre 2026)

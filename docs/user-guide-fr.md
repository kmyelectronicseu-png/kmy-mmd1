# Guide d'utilisation du KMY MMD-100

Ce guide décrit la version **1.4.1** de l'application KMY MMD-100 (décembre 2026).

Le KMY MMD-100 est un appareil de test qui sert à trouver les pannes sur les cartes électroniques. Sans mettre la carte sous tension, il applique un petit signal de test au point que vous touchez avec la sonde et trace la courbe courant-tension de ce point. Vous pouvez enregistrer les courbes d'une carte en bon état et les comparer à celles d'une carte en panne, ou mesurer deux cartes en même temps avec les deux sondes. L'appareil comporte aussi un oscilloscope à deux canaux et un multimètre.

## Partie A : Présentation

### 1. À quoi sert l'appareil

Vous pouvez utiliser l'appareil pour trois usages différents.

**En test de courbe**, un signal de test que vous réglez avec précision est appliqué à un point d'une carte hors tension, et la courbe courant-tension (V-I) caractéristique de ce point est tracée. Les résistances, les condensateurs, les bobines et les diodes donnent chacun une courbe qui leur est propre. Il devient ainsi plus facile de distinguer la courbe d'un composant en bon état de celle d'un composant défectueux.

**En enregistrement et test de carte**, vous chargez dans l'application la photo d'une carte en bon état, puis vous mesurez et enregistrez ses points un par un. Quand vous testez une autre carte, en panne, l'application compare chaque point, dans l'ordre, à la carte de référence enregistrée et montre sur la photo de la carte les points dont la courbe est différente. Vous pouvez aussi obtenir les résultats sous forme de rapport Excel et vous en servir pour examiner dans leur ensemble le composant ou la zone en panne sur la carte.

**L'oscilloscope et le multimètre** servent, eux, à suivre des signaux et à mesurer des tensions sur des circuits en fonctionnement, c'est-à-dire sous tension. Dans ces deux modes, l'appareil n'envoie aucun signal : il se contente de mesurer.

> **Attention :** avant de commencer un test de courbe, coupez l'alimentation de la carte et assurez-vous que ses condensateurs sont déchargés. Un test de courbe sur une carte sous tension peut endommager le KMY MMD-100. En modes oscilloscope et multimètre, n'appliquez pas plus de ±50 V aux sondes. Les tensions qui dépassent cette limite endommagent aussi l'appareil. Pour les informations techniques détaillées, consultez la [fiche technique](https://github.com/kmyelectronicseu-png/kmy-mmd1/blob/main/docs/pdf/kmy-mmd100-datasheet-tr.pdf) (en turc).

### 2. L'appareil et ses connexions

![Vue d'ensemble de l'appareil](images/fr/device-overview.jpg)

La face avant comporte quatre douilles banane de 4 mm, compatibles avec les cordons de multimètre standard. Les deux douilles extérieures sont **Sonde 1** et **Sonde 2**, les deux du milieu sont la masse (**GND**). Vous devez relier une borne de la carte ou du composant à mesurer à la ligne de signal et l'autre à la ligne GND, sinon vous ne pourrez pas mesurer sa caractéristique courant-tension. Pour un test ou un enregistrement de carte, nous vous conseillons de relier en permanence la sonde GND de l'appareil à la masse de la carte et de déplacer la sonde de signal d'un point de mesure à l'autre. Cela vous facilite beaucoup le travail.

La face arrière comporte l'entrée de l'adaptateur 12 V et un port USB-C. Le port USB-C sert à la fois à la communication et à la mise à jour du micrologiciel de l'appareil. L'appareil est alimenté uniquement par l'adaptateur 12 V. Le côté USB-C dispose d'une isolation galvanique.

### 3. Ce qu'il vous faut

Pour faire fonctionner l'appareil, l'adaptateur 12 V que nous livrons avec lui suffit. Pour l'utiliser sur ordinateur, il vous faut Windows 10 ou Windows 11 en 64 bits et un câble USB.

Sur ordinateur, l'application peut se connecter à l'appareil par câble USB ou par Wi-Fi. Quand l'application n'est pas connectée à l'appareil par USB, le Wi-Fi de l'appareil s'active de lui-même. À la sortie du carton, l'appareil diffuse un réseau sans mot de passe nommé **KMY MMD-100**. Vous pouvez connecter votre téléphone ou votre ordinateur à ce réseau, puis vous connecter à l'appareil depuis l'application. Pour modifier les réglages Wi-Fi, voir la section 17.

Pour l'utiliser avec un téléphone ou une tablette, il faut Android 7.0 ou une version plus récente et un processeur ARM 64 bits. L'application mobile se connecte à l'appareil uniquement par Wi-Fi.

## Partie B : Installation et première connexion

### 4. Installer l'application

#### Windows

1. Ouvrez la [page de la dernière version](https://github.com/kmyelectronicseu-png/kmy-mmd1/releases/latest).
2. Téléchargez le fichier **KMY-MMD-100-Kurulum.exe** et lancez-le.
3. Choisissez la langue d'installation. Ce choix concerne uniquement les écrans d'installation ; vous pourrez changer la langue de l'application plus tard dans **Paramètres**.
4. Suivez les étapes jusqu'au bout. L'application est installée dans le dossier `%LocalAppData%\Programs\KMY MMD-100`.

#### Android

1. Depuis la même page, téléchargez le fichier **KMY-MMD-100-Mobil.apk** et ouvrez-le.
2. Si le téléphone demande une autorisation, activez l'option « Autoriser cette source », puis lancez l'installation.

L'application mobile se connecte à l'appareil uniquement par Wi-Fi. Les fonctions de mesure, de comparaison et de test de carte sont les mêmes que sur ordinateur. Vous ne pouvez pas mettre à jour le micrologiciel de l'appareil depuis le téléphone : il faut pour cela un ordinateur et un câble USB.

### 5. Première connexion à l'appareil

Branchez l'adaptateur 12 V sur l'appareil. Reliez l'appareil à l'ordinateur avec le câble USB et ouvrez l'application **KMY MMD-100**. Dans la liste du haut, choisissez le port COM de l'appareil, puis cliquez sur **Connecter**.

Après la mise sous tension, l'appareil se prépare pendant environ 13 à 15 secondes. Pendant ce temps, la sortie de test et le choix du mode ne sont pas disponibles. Tenez compte de ce délai quand vous vous connectez à l'appareil.

Si vous obtenez une erreur de connexion juste après avoir branché le câble, attendez quelques secondes et réessayez. Si cela ne suffit pas, débranchez l'adaptateur et rebranchez-le. Si le problème persiste, écrivez-nous à [kmyelectronics.eu@gmail.com](mailto:kmyelectronics.eu@gmail.com). Toutes nos coordonnées sont dans la section 22.

### 6. Première mesure

Pour un premier essai, prenez une résistance de valeur connue, entre 100 Ω et 10 kΩ.

1. Reliez une patte de la résistance à **Sonde 1** et l'autre à la douille **GND** voisine.
2. Réglez **Tension** sur **Basse** et **Calibre de Courant** sur **Moyenne**.
3. Appuyez sur le bouton **Sortie** pour activer la sortie.
4. Une droite inclinée passant par le centre apparaît sur le graphique. La fiche de résultat, en dessous, affiche l'impédance de la résistance, avec un angle proche de 0°.
5. Pour terminer la mesure, appuyez de nouveau sur **Sortie**.

Vous trouverez les courbes caractéristiques des autres composants électroniques dans la section 9.

## Partie C : Test de courbe

### 7. Fonctionnement du test de courbe

![Fenêtre principale](images/fr/main-window.png)

La fenêtre principale présente les réglages de mesure à gauche, le graphique au centre et, à droite, les onglets **Comparaison**, **Enregistrement de Carte** et **Test de Carte**.

L'appareil applique une tension sinusoïdale entre les deux bornes auxquelles la sonde est reliée et mesure en même temps le courant qui passe. Le graphique trace le courant en fonction de la tension. Une résistance forme une droite inclinée, un condensateur ou une bobine une ellipse, et une diode une ligne qui se coude en un point.

La courbe tracée montre le comportement caractéristique de l'ensemble des composants présents entre les deux bornes. Vous pouvez mesurer avec **Sonde 1** ou **Sonde 2** seule, ou utiliser les deux sondes en même temps en mode **Synchro**.

### 8. Réglages de base

La vue **Simple** propose trois réglages : la tension, la fréquence et le calibre de courant. La tension et la fréquence ont chacune quatre options.

| Option | Tension (crête) | Fréquence |
| :--- | :---: | :---: |
| **Basse** | 2,5 V | 10 Hz |
| **Moyenne-1** | 5 V | 50 Hz |
| **Moyenne-2** | 10 V | 100 Hz |
| **Élevée** | 15 V | 1000 Hz |

La tension est la valeur de crête du signal de test. Pour un composant inconnu, il est conseillé de commencer la mesure avec la tension la plus basse. Les composants comme les diodes ne conduisent pas avant d'atteindre une certaine tension ; si vous ne voyez pas de coude sur la courbe, augmentez la tension d'un niveau.

La fréquence modifie la forme de la courbe pour les composants comme les condensateurs et les bobines. La courbe d'une résistance, elle, ne change pas avec la fréquence. Par exemple, un condensateur de 100 nF ressemble presque à une ligne fine à 10 Hz et devient une ellipse bien visible à 1000 Hz.

Le calibre de courant détermine la sensibilité avec laquelle l'appareil mesure le courant.

| Calibre | Quand l'utiliser |
| :--- | :--- |
| **Sensible** | Pour mesurer des condensateurs, des résistances de forte valeur et des composants qui consomment très peu de courant |
| **Moyenne** | Vous pouvez l'utiliser comme calibre de départ standard pour un composant inconnu |
| **Élevée** | Vous pouvez l'utiliser pour tester des résistances de faible valeur, des diodes en conduction et des composants qui consomment beaucoup de courant |

Si le haut de la courbe est coupé, ou si un avertissement indique que le signal est à sa limite, baissez la tension ou changez de calibre de courant. Sur un composant qui consomme peu de courant, le calibre réglé sur **Élevée** peut afficher une droite plate et horizontale. Dans ce cas, passez à **Sensible** et mesurez de nouveau. Une droite horizontale ne suffit pas, à elle seule, à prouver que le composant est défectueux.

### 9. Fiche de résultat et exemples de courbes

La fiche de résultat, sous le graphique, affiche l'impédance du point mesuré, par exemple **Impédance 1.00 kΩ ∠0°**. Le premier nombre est le module de l'impédance, le nombre après le signe ∠ est l'angle de phase. L'angle vous donne une idée du composant : il est proche de 0° pour une résistance, de -90° pour un condensateur et de +90° pour une bobine. Un angle intermédiaire indique une résistance associée à un condensateur ou à une bobine.

S'il n'y a aucune liaison entre les bornes, la fiche affiche **CIRCUIT OUVERT** ; si les bornes sont en court-circuit, elle affiche **COURT-CIRCUIT**. Pour les composants qui ne conduisent qu'au-delà d'une certaine tension, comme les diodes, le seuil de conduction apparaît aussi en bas de la fiche, par exemple **Seuil de conduction 0.62 V @ 1 mA**.

Pour voir le circuit équivalent qui correspond au signal de test appliqué, activez **Circuit Équivalent**, encore en phase BETA, dans l'onglet **Visibilité** (section 10).

Le KMY MMD-100 mesure toujours entre deux bornes. Sur un composant à trois pattes comme un transistor ou un MOSFET, c'est vous qui savez quelles pattes vous mesurez ; l'appareil ne peut pas le savoir. Le résultat montre uniquement la courbe caractéristique entre ces deux pattes. C'est pourquoi il revient à l'utilisateur d'avoir les compétences techniques nécessaires pour interpréter ce qu'il déduit des mesures.

Les exemples ci-dessous montrent les formes de courbe que vous rencontrerez en examinant des composants électroniques courants.

#### Résistance

Elle donne une droite inclinée qui passe par le centre. Plus la résistance est faible, plus la droite est raide ; plus elle est forte, plus la droite se couche. Changer la fréquence ne modifie pas la droite.

![Courbe d'une résistance](images/fr/curve-resistor.png)

#### Condensateur

Il trace une ellipse. Quand la fréquence augmente, l'ellipse s'élargit ; quand elle diminue, l'ellipse s'amincit.

![Courbe d'un condensateur](images/fr/curve-capacitor.png)

#### Bobine

Une bobine trace elle aussi une ellipse, mais à l'inverse du condensateur : quand la fréquence augmente, l'ellipse s'amincit ; quand elle diminue, l'ellipse s'élargit. Aux fréquences de test, l'impédance des bobines de faible valeur est très basse. Il est donc normal de voir, pour la plupart des bobines, une droite raide, proche d'un court-circuit. Le KMY MMD-100 n'est pas un LCR-mètre. Vous reconnaissez tout de suite une bobine coupée à sa courbe, mais pour vérifier la valeur d'une bobine, vous devez utiliser un LCR-mètre.

![Courbe d'une bobine](images/fr/curve-inductor.png)

#### Condensateur et ESR

La résistance interne du condensateur (ESR) fait pencher l'ellipse sur le côté. L'angle affiché sur la fiche de résultat s'éloigne alors de -90° pour se rapprocher de 0°. Cette information vous aide à rechercher les condensateurs défectueux. Sur les condensateurs électrolytiques asséchés ou vieillis, l'ESR augmente et l'ellipse paraît plus couchée que celle d'un condensateur en bon état. Comparez le condensateur suspect à un condensateur en bon état de même valeur, ou à la carte de référence.

![Courbe d'un condensateur + ESR](images/fr/curve-capacitor-esr.png)

#### Diode

Dans le sens inverse, vous voyez une droite plate et horizontale ; dans le sens direct, un coude : au-delà d'une certaine tension, la courbe monte rapidement. Pour une diode au silicium, ce seuil se situe vers 0,6-0,7 V. Il est plus bas pour les diodes Schottky et plus haut pour les LED.

![Courbe d'une diode](images/fr/curve-diode.png)

#### Diode Zener

Dans le sens direct, elle conduit comme une diode normale ; dans le sens inverse, elle forme un coude quand la tension atteint la tension Zener. Comme la tension de test est de 15 V au maximum, le coude inverse n'apparaît pas si la tension Zener est supérieure à cette valeur.

![Courbe d'une Zener](images/fr/curve-zener.png)

#### Diode TVS

Une TVS unidirectionnelle donne une courbe semblable à celle d'une diode Zener. Avec une TVS bidirectionnelle, vous voyez une courbe symétrique, qui forme un coude à la même tension dans les deux sens.

![Courbe d'une TVS bidirectionnelle](images/fr/curve-tvs-bidirectional.png)

#### MOSFET grille-source

Comme la grille d'un MOSFET est isolée, il y passe très peu de courant. Sur les petits MOSFET, la capacité de grille est de quelques pF, trop faible pour être mesurée, et la fiche peut afficher **CIRCUIT OUVERT**. Sur les MOSFET de puissance, en revanche, une capacité de quelques nF trace une ellipse fine. Ici, un circuit ouvert ne signifie pas à lui seul une panne.

![Courbe MOSFET grille-source](images/fr/curve-mosfet-gs.png)

#### MOSFET drain-source

Quand la grille est laissée en l'air ou court-circuitée à la source, vous voyez entre drain et source la diode intrinsèque du MOSFET. Son seuil peut être un peu plus élevé que celui d'une diode de signal ordinaire.

![Courbe MOSFET drain-source](images/fr/curve-mosfet-ds.png)

#### Transistor base-émetteur

La jonction se comporte comme une diode. Le seuil se situe généralement entre 0,65 et 0,70 V.

![Courbe transistor base-émetteur](images/fr/curve-transistor-be.png)

#### Transistor base-collecteur

Cette jonction se comporte elle aussi comme une diode. Son seuil peut être un peu plus bas que celui de la jonction base-émetteur.

![Courbe transistor base-collecteur](images/fr/curve-transistor-bc.png)

#### Transistor collecteur-émetteur

Quand la base est laissée en l'air, aucun courant ne passe entre collecteur et émetteur, et la fiche peut afficher **CIRCUIT OUVERT**. C'est normal, puisque la base n'est pas commandée : cela ne signifie pas une panne.

![Courbe transistor collecteur-émetteur](images/fr/curve-transistor-ce.png)

Quand vous mesurez sur la carte, les autres chemins branchés en parallèle sur le composant influencent aussi le résultat. Si vous avez un doute sur le résultat, il peut être nécessaire de déconnecter une patte du composant de la carte et de refaire la mesure.

### 10. Réglages avancés

![Panneau avancé](images/fr/advanced-panel.png)

Dans la vue **Avancé**, vous pouvez régler la tension à la valeur de votre choix entre 0,1 V et 15 V, et la fréquence entre 1 Hz et 1000 Hz. La nouvelle valeur s'applique aussitôt, pendant que vous déplacez le curseur. Pour atteindre une valeur précise, utilisez les boutons **−** et **+** ; la tension change par pas de 0,05 V et la fréquence par pas de 1 Hz. Le fonctionnement à 1 Hz est une possibilité que la plupart des appareils similaires n'offrent pas.

Pour **Forme d'Onde**, vous avez le choix entre sinusoïdale, triangulaire, carrée, dents de scie et CC.

**Bias manuel** décale le centre du signal de test au-dessus ou au-dessous de zéro. La valeur change tant que vous maintenez une flèche enfoncée. Vous pouvez choisir la taille de chaque pas : 10 mV, 100 mV ou 1 V. **Réinitialiser** ramène le centre à zéro. Ce réglage est désactivé au départ ; laissez-le désactivé si vous ne faites pas un test particulier.

Dans cette vue, le **Calibre de Courant** se choisit séparément pour chaque sonde. Pour une comparaison, utilisez le même calibre sur les deux sondes ; sinon, les courbes ne concordent pas et la comparaison peut être faussée.

Si **Auto-détection** est activée, l'application choisit elle-même la tension, la fréquence et le calibre de courant selon le composant que vous touchez.

**AUTO-OPTIMISATION** cherche une fois le réglage adapté à votre point de test et règle l'appareil en conséquence pour la mesure de ce point.

En mode **Balayage**, l'un des trois réglages (tension, fréquence ou calibre de courant) varie pas à pas, les deux autres restent fixes, et les résultats sont tracés les uns sur les autres. Par exemple, si la courbe change pendant un balayage en fréquence, le composant a un effet de condensateur ou de bobine. Si elle ne change pas, le composant se comporte comme une résistance.

L'onglet **Visibilité** propose trois options. **Référence** affiche la courbe enregistrée en même temps que la mesure en direct. **Circuit Équivalent** dessine un schéma de circuit simple, déduit de la mesure. Vous voyez ainsi à quel circuit ce point équivaut avec les réglages choisis. Ce schéma peut changer quand vous modifiez la tension, la fréquence ou le calibre de courant. La fonction est encore en phase d'essai : elle est donc marquée **BETA** et désactivée au premier lancement. **Figer**, enfin, maintient à l'écran la courbe du point mesuré. Une fois la courbe figée, elle reste affichée même si vous retirez la sonde du point.

### 11. Mesure avec deux sondes et mode Synchro

Quand **Sonde 1** ou **Sonde 2** est sélectionnée seule, le signal de test est appliqué uniquement à cette sonde. En mode **Synchro**, les deux sondes reçoivent le même signal en même temps. Vous devez utiliser ce mode pour comparer deux composants côte à côte, en direct.

Si les charges sur les deux sondes sont très différentes, un avertissement jaune apparaît à l'écran ; sur téléphone, il s'affiche dans le bandeau d'état du haut. Par exemple, quand l'une des sondes est en l'air, la lecture de l'autre peut s'écarter d'environ 1 %. L'avertissement n'invalide pas la mesure : il vous signale simplement d'être attentif. Pour un résultat plus précis, passez en mode **Sonde 1** ou **Sonde 2** et mesurez avec une seule sonde.

## Partie D : Comparaison et test de carte

### 12. Comparaison

![Panneau de comparaison](images/fr/compare-panel.png)

Le panneau **Comparaison** propose trois options.

Quand **Inactif** est sélectionné, aucune comparaison n'est faite.

**Direct ↔ Référence** compare la courbe actuelle à une courbe que vous avez enregistrée auparavant. Quand vous appuyez sur **Capturer Référence**, la courbe affichée devient la référence. Vous pouvez enregistrer la référence dans un fichier et la recharger plus tard.

**Sonde 1 ↔ Sonde 2** compare en direct les courbes des deux sondes. Vous placez la carte en bon état et la carte en panne côte à côte, et vous posez les sondes sur le même point des deux cartes. Comme les deux mesures sont faites en même temps, les écarts dus au temps ou à l'environnement n'influencent pas le résultat.

L'application calcule en pourcentage la ressemblance entre les deux courbes et la compare au seuil choisi. Si la ressemblance est au-dessus du seuil, elle affiche **CORRESPONDANCE** ; en dessous, **NON-CORRESPONDANCE**. Le seuil est de 90 % au départ. **Sensibilité de coude** (Inactif, Normal, Élevé) donne plus de poids aux différences aux endroits où la courbe se coude, ce qui permet une comparaison plus fine sur les composants comme les diodes.

S'il n'y a pas de courant mesurable, **PAS DE MESURE** s'affiche à la place du résultat. Vérifiez alors le contact des sondes et le calibre de courant.

Un résultat NON-CORRESPONDANCE indique que le point diffère de la référence ; il ne prouve pas que le composant est défectueux. Pour décider, vous devez aussi tenir compte de la structure du circuit et des autres mesures.

### 13. Enregistrement et test de carte

L'enregistrement de carte accélère votre travail quand vous avez affaire à beaucoup de cartes du même modèle. Une fois les points d'une carte en bon état enregistrés, vous pouvez tester chaque carte par rapport à cet enregistrement.

#### Enregistrer une carte en bon état

![Enregistrement de carte](images/fr/board-record-interface.png)

1. Choisissez un dossier de projet. La photo de la carte et les points de test sont conservés dans ce dossier. Vous pouvez copier le dossier sur un autre ordinateur et l'y ouvrir.
2. Ajoutez la photo de la carte. Une photo nette et sans ombre, prise juste au-dessus de la carte, facilitera votre travail.
3. Activez la sortie et enregistrez les points de l'une des deux façons ci-dessous.
4. Pour changer l'ordre de test, faites glisser les points à la place voulue.

Vous n'avez pas besoin de toucher l'ordinateur pour mesurer : vos deux mains peuvent rester sur les sondes. Quand la sonde touche un point, l'application attend que la courbe se stabilise et prend la mesure d'elle-même. Un son vous indique que la mesure est terminée ; vous pouvez alors lever la sonde.

**Point unique :** Touchez le point et levez la sonde quand vous entendez le son. La mesure est conservée jusqu'à ce que vous l'enregistriez. Marquez le point sur la photo, donnez-lui un nom comme R14, C7 ou U3-1 et appuyez sur **ENREGISTRER LE POINT**. Vous pouvez aussi marquer le point d'abord et mesurer ensuite.

**À la suite :** Cette façon est plus rapide quand il y a beaucoup de points. Marquez d'abord tous les points sur la photo, dans l'ordre, puis appuyez sur **DÉMARRER L'ENREGISTREMENT**. L'application montre sur la photo le point à toucher. Le point est enregistré quand la sonde le touche, et l'application passe au suivant quand vous la levez. **Annuler le dernier** supprime le dernier enregistrement et revient à ce point, **Passer** laisse le point pour plus tard.

Si **Signature multi-étapes** est activée, chaque point est enregistré à 3 ou 4 tensions et fréquences différentes. L'enregistrement prend plus de temps, mais pendant le test, le point est aussi comparé dans ces différentes conditions. Vous entendez un petit tic à chaque étape, puis le son de mesure quand toutes sont terminées. Si vous levez la sonde avant ce son, l'application vous le signale. Touchez alors à nouveau le même point.

#### Tester une carte

![Test de carte](images/fr/board-test-interface.png)

Appuyez sur **Démarrer Test** et posez la sonde sur les points, dans l'ordre. Chaque mesure est automatiquement comparée à la mesure enregistrée pour ce point. Quand la mesure correspond à l'enregistrement, le point est marqué comme réussi et l'application passe d'elle-même au point suivant. Si elle ne correspond pas, l'application attend sur ce point : vérifiez que la sonde touche bien le point et, si le résultat ne change pas, appuyez sur **Marquer en écart**. Le point est marqué en écart avec le pourcentage de similarité actuel et le test passe au point suivant. Les points non conformes apparaissent sur la photo avec une marque rouge. À la fin du test, vous pouvez les mesurer de nouveau en les touchant dans la liste ou sur la photo.

Vous pouvez mettre le test en pause ou, si vous le souhaitez, ignorer un point. Un point ignoré est marqué comme ignoré, pas en rouge. **Tester les restants** complète les points qui n'ont pas encore été mesurés et ceux qui ont été ignorés.

Avec **Exporter Rapport Excel**, vous pouvez exporter les résultats dans un fichier Excel. Le rapport contient trois feuilles : les résultats point par point, un résumé et un plan de la carte qui indique les points réussis et échoués.

## Partie E : Oscilloscope et multimètre

### 14. Oscilloscope

![Mode oscilloscope](images/fr/oscilloscope-mode.png)

En mode oscilloscope, l'appareil n'envoie aucun signal : les sondes mesurent uniquement le signal qui vient de l'extérieur. Les entrées acceptent des tensions jusqu'à ±50 V. Le Canal 1 est tracé en cyan, le Canal 2 en jaune. Ce sont les mêmes couleurs que Sonde 1 et Sonde 2 en test de courbe.

La base de temps se règle de 1 µs/div à 2 s/div. L'application règle elle-même la fréquence d'échantillonnage selon la base de temps et l'affiche à l'écran. À 5 ms/div et aux bases de temps plus rapides, l'appareil capture le signal à grande vitesse, par blocs. La vitesse monte jusqu'à 857 kS/s avec un seul canal actif, et jusqu'à 428 kS/s par canal avec deux canaux actifs. À 10 ms/div et aux bases de temps plus lentes, le signal arrive en continu, et la moyenne de plusieurs échantillons est calculée pour réduire le bruit. Aux bases de temps les plus rapides, le niveau continu est lu avec moins de précision ; pour mesurer une tension continue avec précision, utilisez le mode multimètre.

#### Déclenchement et affichage

Le bouton **AUTO** règle de lui-même la base de temps, l'échelle verticale, la position et le niveau de déclenchement en fonction du signal. S'il ne trouve pas de signal exploitable, il laisse l'échelle sur une valeur large et sûre.

Parmi les modes de déclenchement, **Auto** rafraîchit l'écran même sans déclenchement. **Normal** ne le rafraîchit que lorsqu'un déclenchement se produit. **Unique** capture une seule image au prochain déclenchement, puis s'arrête. Le bouton **50 %** place le niveau de déclenchement exactement au milieu du signal. Vous pouvez déplacer la ligne de base et le repère de déclenchement en les faisant glisser avec la souris.

**Moyennage** affiche, pour un signal répétitif, la moyenne des 4, 16, 64 ou 256 dernières acquisitions et réduit le bruit. Seules les acquisitions déclenchées entrent dans la moyenne. Un indicateur à l'écran, comme « Moy. 12/64 », indique combien d'acquisitions ont été réunies. La fonction est désactivée au départ.

**Interpolation** détermine comment l'espace entre les échantillons est tracé aux bases de temps les plus rapides. **Linéaire** relie les échantillons par des droites. **sin(x)/x** donne un tracé plus lisse et plus fidèle au signal. Au départ, Linéaire est sélectionné.

#### Outils complémentaires

Quand **CH1−CH2** est activé, la tension de différence entre le Canal 1 et le Canal 2 est affichée comme une trace séparée.

Quand **Persistance** est activée, les dernières acquisitions restent à l'écran sous forme de traces pâles. Il devient plus facile de voir les perturbations occasionnelles et la gigue.

Avec **Forme d'onde de référence**, vous pouvez conserver la forme d'onde affichée et la montrer par-dessus le signal en direct. Conservez la forme d'onde d'un point de la carte en bon état avec **Enregistrer l'actuelle**, puis regardez le même point sur la carte en panne. La forme d'onde enregistrée apparaît à l'écran sous le nom **REF**. **Afficher** la montre ou la masque, et **Supprimer la référence** l'efface.

Quand **Statistiques** est activé, la plus petite et la plus grande valeur vues jusque-là s'affichent aussi à côté de chaque valeur de la barre de mesures.

#### Mesures, enregistrement et export

La barre de mesures affiche **Vpp**, **Moyenne**, **Vrms** et **Fréquence**. Vous choisissez celles qui s'affichent parmi 11 mesures au total. Les tensions sont écrites en volts, avec jusqu'à trois chiffres après le point décimal.

**REVOIR** arrête le flux en direct. Comme l'application enregistre en continu les 20 dernières secondes en arrière-plan, vous pouvez remonter dans cet enregistrement et agrandir le moment qui vous intéresse. La molette de la souris agrandit la zone sous le curseur, et faire glisser une zone vide déplace l'enregistrement dans le temps. Les boutons **Déclenchement précédent** et **Déclenchement suivant** vous font passer d'un point de déclenchement à l'autre dans l'enregistrement. L'enregistrement de 20 secondes est conservé à 10 ms/div et aux bases de temps plus lentes ; aux bases de temps plus rapides, vous pouvez examiner le dernier bloc capturé.

Sur ordinateur, certaines actions se font aussi au clavier :

| Touche | Fonction |
| :--- | :--- |
| Espace | Arrête ou relance le flux |
| S | Acquisition unique |
| ← / → | Recule ou avance dans l'enregistrement |
| Début / Fin | Va au début ou à la fin de l'enregistrement |
| + / − | Agrandit ou réduit |

Vous pouvez enregistrer l'image de l'écran au format PNG et les données affichées dans un fichier CSV. Les données du fichier CSV peuvent être examinées dans un tableur ou avec des outils d'intelligence artificielle.

### 15. Multimètre

![Mode multimètre](images/fr/multimeter-mode.png)

Les deux sondes mesurent la tension en même temps, indépendamment l'une de l'autre. L'appareil détermine lui-même si la tension est alternative ou continue et choisit la plage de mesure. Les valeurs s'affichent en volts avec trois décimales, par exemple **0.068 V**. L'interrupteur en haut à droite de la fiche de chaque sonde active ou désactive ce canal.

**REL** prend comme zéro la valeur au moment où vous appuyez, puis n'affiche plus que l'écart. **MIN/MAX** garde la valeur la plus basse et la valeur la plus haute vues pendant la mesure. **HOLD** fige la valeur affichée.

Dans ce mode non plus, l'appareil n'envoie aucun signal. Vérifiez que le canal que vous voulez mesurer est activé. Une sonde laissée en l'air peut capter des parasites et afficher une valeur différente de zéro : c'est normal.

## Partie F : Paramètres et connexion

### 16. Paramètres

![Paramètres](images/fr/settings-device.png)

Vous ouvrez **Paramètres** avec l'icône en forme d'engrenage de la barre du haut. C'est là que vous choisissez la langue de l'application : turc, anglais, allemand, espagnol ou français.

Les paramètres indiquent aussi la version du micrologiciel et le numéro de série de l'appareil, et donnent accès à la configuration Wi-Fi et au lien vers ce guide. La version de l'application figure dans la partie **À Propos**. Les informations sur les mises à jour sont dans la section 19.

### 17. Utilisation en Wi-Fi

![Configuration Wi-Fi](images/fr/wifi-setup.png)

Vous pouvez vous connecter à l'appareil en Wi-Fi de deux façons.

Avec **Se connecter à un réseau**, l'appareil rejoint le réseau Wi-Fi de votre domicile ou de votre lieu de travail. Si votre ordinateur ou votre téléphone est sur le même réseau, il voit l'appareil et vous pouvez vous y connecter en Wi-Fi depuis l'application.

Avec **Diffuser son propre réseau**, l'appareil crée son propre réseau Wi-Fi et vous vous connectez directement à ce réseau. Pour que l'application voie l'appareil, votre téléphone ou votre ordinateur doit être connecté à ce réseau. Ce réseau n'a pas d'accès à Internet : tant que vous y restez connecté, votre téléphone ou votre ordinateur ne peut pas aller sur Internet par le Wi-Fi.

#### Configuration depuis l'application

1. Connectez l'appareil en USB et ouvrez **Paramètres → Configuration Wi-Fi**.
2. Choisissez le mode de connexion, puis saisissez le nom du réseau et son mot de passe. Avec **Diffuser son propre réseau**, le mot de passe doit comporter au moins 8 caractères ; si vous le laissez vide, le réseau sera sans mot de passe.
3. Si vous avez choisi **Se connecter à un réseau**, vous pouvez régler **Adresse IP** sur **Automatique** ou **Statique**. Pour une configuration simple, laissez **Automatique**. Si vous voulez que l'appareil ait toujours la même adresse, choisissez **Statique** et saisissez l'adresse IP, la passerelle et le masque de sous-réseau. Pour éviter un conflit d'adresses IP, aucun autre appareil de votre réseau ne doit utiliser cette adresse.
4. Appuyez sur **Envoyer à l'Appareil**, puis débranchez le câble USB.

Après ces étapes, l'application attend que l'appareil rejoigne le réseau, ce qui peut prendre jusqu'à 15 secondes. Quand l'appareil apparaît dans la liste Wi-Fi, appuyez sur **Connecter** : l'application se connecte à l'appareil par le réseau.

Si l'appareil n'est pas trouvé sur le réseau, l'application vous prévient. Dans ce cas, vérifiez que l'appareil est sous tension, que le câble USB est débranché et que l'ordinateur est sur le même réseau que l'appareil.

#### Configuration depuis le navigateur

Un appareil dont le Wi-Fi n'a pas été configuré, ou a été réinitialisé, diffuse un réseau sans mot de passe nommé **KMY MMD-100**. Câble USB débranché, connectez-vous à ce réseau avec votre téléphone ou votre ordinateur. La page de configuration s'ouvre d'elle-même ; sinon, tapez **192.168.4.1** dans le navigateur.

#### Si l'appareil n'apparaît pas dans la liste

Certains modems empêchent les appareils du réseau de se voir entre eux. Dans ce cas, vous pouvez saisir l'adresse IP de l'appareil à la main. Sur ordinateur, utilisez l'icône **IP Manuel** ; sous Android, ce champ se trouve en bas de l'écran de connexion. Vous trouverez l'adresse dans la liste des appareils connectés de votre modem. Si vous avez donné une adresse IP statique, saisissez cette adresse.

L'appareil n'accepte qu'une seule connexion à la fois. Si un autre ordinateur ou téléphone y est connecté, l'appareil apparaît dans la liste comme **OCCUPÉ**.

Si la connexion Wi-Fi est coupée, l'application se reconnecte d'elle-même. Si la coupure a duré moins de 30 secondes, la sortie de test se rallume aussi avec les mêmes réglages et un message à l'écran vous le signale. Après une coupure plus longue, la sortie reste coupée ; rallumez-la vous-même pour continuer.

**Réinitialiser les Paramètres** efface les réglages Wi-Fi enregistrés dans l'appareil. L'appareil recommence alors à diffuser le réseau **KMY MMD-100**.

### 18. Utilisation sur téléphone et tablette

L'application Android offre toutes les fonctions de mesure, de comparaison et de test de carte de la version pour ordinateur.

Quand vous passez à une autre application ou que l'écran s'éteint, la connexion avec l'appareil est maintenue et la sortie de test reste allumée si elle l'était. Coupez la sortie avant de toucher le composant. Quand vous retirez l'application de la liste des applications récentes, la connexion se ferme aussi.

Le bandeau d'état, en haut de l'écran, s'ouvre quand vous le touchez ou le tirez vers le bas. Vous y voyez l'état de la connexion, les avertissements et, si un réglage est verrouillé, la raison. Les raccourcis **Outils**, **Paramètres** et **Connecter / Déconnecter** s'y trouvent aussi. Le bandeau s'ouvre de lui-même en cas d'avertissement important.

Le bandeau de commande, en bas, s'ouvre quand vous le touchez ou le tirez vers le haut, et reste à la hauteur où vous le lâchez. Il contient les réglages de mesure, le choix entre Test de Courbe, Oscilloscope et Multimètre, et les raccourcis de tension, de fréquence et de calibre de courant.

![Interface mobile](images/fr/mobile-interface.png)

**Comparaison**, **Enregistrement de Carte** et **Test de Carte** sont dans le menu **Outils**. Les réglages généraux sont dans **Paramètres**. Depuis le panneau de connexion, vous pouvez rechercher l'appareil sur le réseau, vous connecter au réseau propre de l'appareil ou saisir l'adresse IP à la main.

Sur le téléphone, les projets de carte, les rapports Excel et les enregistrements d'oscilloscope sont conservés dans le dossier propre à l'application (`Android/data/com.kmy.mmd100/files`). Vous choisissez la photo de la carte dans la galerie. Quand un rapport Excel ou un enregistrement d'oscilloscope est créé, une notification apparaît en bas de l'écran : son bouton **Partager** vous permet d'envoyer le fichier par e-mail, par une messagerie ou vers Drive. Vous pouvez aussi accéder à ces fichiers en reliant le téléphone à un ordinateur avec un câble USB.

Le micrologiciel de l'appareil ne peut pas être mis à jour depuis le téléphone, mais l'application mobile elle-même peut l'être. Quand une nouvelle version sort, le bouton de mise à jour dans **Paramètres** la télécharge, et vous confirmez dans l'écran d'installation ouvert par le téléphone.

### 19. Mises à jour

La partie mise à jour de **Paramètres** vérifie s'il existe une nouvelle version de l'application et du micrologiciel de l'appareil. Pendant la mise à jour, l'application se ferme puis se rouvre avec la nouvelle version : c'est normal.

Il n'est pas nécessaire que l'appareil soit connecté pour mettre à jour l'application. Le micrologiciel de l'appareil, lui, se met à jour uniquement depuis un ordinateur, câble USB branché ; il ne peut pas être mis à jour par Wi-Fi ni depuis un téléphone.

La recherche de mises à jour nécessite une connexion à Internet. Sans Internet, l'application vous prévient et la mise à jour ne peut pas se faire.

## Partie G : Informations techniques et dépannage

### 20. Caractéristiques techniques

| Caractéristique | Valeur |
| :--- | :--- |
| Tension de test | ±15 V au maximum (crête) |
| Courant de test | ±15 mA au maximum |
| Fréquence de test | 1 Hz à 1 kHz |
| Entrées de sonde | 2 actives + 2 masses |
| Canaux oscilloscope et multimètre | 2 |
| Plage de tension d'entrée | ±50 V |
| Bande passante de l'oscilloscope | 50 kHz |
| Fréquence d'échantillonnage | 857 kS/s sur un canal, 428 kS/s par canal sur deux canaux |
| Base de temps | 1 µs/div à 2 s/div |
| Enregistrement continu | Les 20 dernières secondes (à 10 ms/div et aux bases de temps plus lentes) |
| Connexion | USB-C, Wi-Fi |
| Alimentation | Adaptateur 12 V |

#### Sécurité

* Avant un test de courbe, coupez l'alimentation de la carte et attendez que les gros condensateurs soient déchargés.
* Le signal de test n'est appliqué qu'en test de courbe. En modes oscilloscope et multimètre, l'appareil n'envoie aucun signal.
* En modes oscilloscope et multimètre, n'appliquez pas plus de ±50 V aux sondes.
* Le bouton rond et rouge d'arrêt d'urgence, à côté du bouton de sortie, coupe immédiatement la sortie de test.
* La sortie de test ne s'active pas tant que l'appareil n'a pas terminé sa préparation au démarrage. Vous pouvez activer la sortie environ 15 secondes après la mise sous tension de l'appareil.
* L'appareil n'est pas conçu pour mesurer la tension du secteur. Ne branchez pas les sondes sur une prise de courant ni sur des lignes haute tension.

### 21. Dépannage

**L'appareil n'apparaît pas dans la liste.** Vérifiez que l'adaptateur 12 V est branché, puis contrôlez le câble USB et le port USB de l'ordinateur. Si vous utilisez le Wi-Fi, assurez-vous que l'ordinateur et l'appareil sont sur le même réseau ; si nécessaire, saisissez l'adresse IP à la main.

**Je suis connecté, mais les réglages sont verrouillés.** Au démarrage, l'appareil se prépare pendant 13 à 15 secondes. Le verrou se lève à la fin de ce délai.

**La sortie de test ne s'active pas.** Attendez la fin de la préparation au démarrage. Si elle ne s'active toujours pas, débranchez l'adaptateur et rebranchez-le. Si le problème persiste, écrivez-nous.

**L'avertissement « L'appareil a coupé la sortie de lui-même » s'affiche.** Quand la connexion est interrompue quelques secondes, l'appareil coupe la sortie de test par sécurité. Rallumez la sortie et reprenez là où vous en étiez.

**L'avertissement « La connexion avec l'appareil a été perdue » s'affiche.** Cela signifie que la connexion a été coupée plus longtemps. Appuyez sur **Connecter** pour vous reconnecter.

**La courbe est une droite plate et horizontale.** Vérifiez le contact de la sonde, la tension de test et le calibre de courant. Augmentez la tension d'un niveau ou passez au calibre **Sensible**.

**PAS DE MESURE s'affiche.** Assurez-vous que la sonde fait vraiment contact. Pour les composants qui consomment très peu de courant, essayez le calibre **Sensible**.

**OCCUPÉ s'affiche.** Un autre ordinateur ou téléphone est connecté à l'appareil. Fermez la connexion sur celui-ci.

**Les mesures dérivent.** Débranchez l'adaptateur et rebranchez-le. Si la dérive persiste, contactez-nous par e-mail pour obtenir une assistance technique.

**La forme d'onde paraît déformée à l'oscilloscope.** Choisissez une base de temps adaptée au signal ou appuyez sur **AUTO**. Aux bases de temps très lentes, les signaux qui varient vite sont moyennés et paraissent aplatis.

**Le téléphone ne trouve pas l'appareil.** Assurez-vous que le téléphone et l'appareil sont sur le même réseau. Si l'appareil diffuse son propre réseau, le téléphone doit être connecté à ce réseau.

**La mise à jour Android ne s'installe pas (« Application non installée »).** Désinstallez l'ancienne version, puis installez la nouvelle depuis la page des versions. La désinstallation supprime aussi les projets de carte et les rapports présents sur le téléphone ; si vous avez des fichiers importants, sauvegardez-les d'abord.

### 22. Contact

Pour vos questions et vos demandes d'assistance, vous pouvez nous contacter :

* E-mail : [kmyelectronics.eu@gmail.com](mailto:kmyelectronics.eu@gmail.com)
* [Page du produit sur GitHub](https://github.com/kmyelectronicseu-png/kmy-mmd1)
* YouTube : [KMY Electronics](https://www.youtube.com/@KMYELECTRONICS)

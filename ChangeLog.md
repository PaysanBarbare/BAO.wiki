[Version 0.6.1]
* Décompression ISO quand BAO est sur un partage se fait sur le partage et non sur le pc
* Ajout d'exceptions dans le pare feu Windows suite au changement exe->a3x
* Retour à une seule version 32bits (j'avais ajouté la version 64 bits pour limiter la détection par les antivirus)
* Ajout de liens
* Correction "infos sauvegarde.txt

[Version 0.6.0]
* Changement exe en a3x (évite la détection par les antivirus)
* Enregistrement de la liste des programmes désinstallés en début d'intervention
* Décompression automatique de webbrowserpassview avec le mot de passe
* Possibilité de supprimer un code de suivi en tech
* Script pour redémarrer DWAgent après AdwCleaner

[Version 0.5.8]
* Ajout de l'éspace disque libre et ram libre en base de la fenêtre
* Inidication espace libre au moment de la désinstallation
* Ajout d'un sous menu pour ajouter des informations de suivi
* Correction point de restauration en double
* Nouveau menu logiciel regroupant tous les liens
* Possibilité d'ajouter des raccourcis vers ses dossiers, fichiers, partages réseau dans le menu favoris
* Ajout du script "SupprimerTuilesW10.ps1" conseillé par CPS31

[Version 0.5.7]
* Démarrage plus rapide
* Ajout d'un bouton pour faire des point de restauration
* Correction sauvegarde rapport
* Ajout des variables d'environnement
* Possibilité d'ajouter des fonctions plus facilement
* Ajout d'une règle dans le pare feu pour ne pas avoir à autoriser au moment de l'envoie du rapport par FTP
* Suppression complète des raccourcis créé par BAO sur le bureau
* Ajout d'un bouton pour passer en mode Technicien/Client
* Ajout d'un script pour afficher les clés WiFi
* Possibilité d'ajouté des exécutables et des dossiers dans "Scripts et Outils"

[Version 0.5.6]
* Ajout bouton "Scripts"
* Légère modification de l'interface

[Version 0.5.5]
* Ajout catégorie "Scripts"
* Correction ISO Windows

[Version 0.5.4]
* Suppression du bouton "Mise à jour OS"
* Ajout d'un bouton "Windows et Office" permettant de télécharger et installer des ISO

[Version 0.5.3]
* Ajout d'une section "Favoris"
* Nom des catégories personnalisables (merci de refaire votre fichier config.ini)
* Lien vers ce site dans A propos et vérification de nouvelle version
* Correction téléchargement des pilotes

[Version 0.5.2]
* Ajout de PrivaZer et ClearDiskInfo dans les liens
* Ajout d'un menu de sélection dans "Nettoyage" incluant PrivaZer
* Gestion de la licence "Donor" de PrivaZer et de l'éxécution en ligne de commande
* Exécution SFX en administrateur automatiquement
* Correction test de mémoire vive

[Version 0.5.1]
* Suivi des interventions (démo ici avec le code 5787)
* Correction bug installation Firefox
* Correction copie sur partage des ISOs de Windows
* Ajout de BCUninstaller dans les liens
* RAZ navigateurs nettoie tous les profils de Google Chrome
* La saisie du mot de passe est maintenant masquée
* Correction erreur lors de l'extraction des fichiers ISO

[Version 0.5.0]
* Ajout des informations de licence
* Mise à disposition des sources

[Version 0.4.1]
* Bureau Distant fonctionne dorénavant avec DWService.net
* Remplacement du test de stabilité par un test de mémoire vive
* Ajout de l'analyseur de performance et du moniteur de fiabilité dans le menu Windows
* Fiabilité de la sauvegarde automatique améliorée
* Ajout d'un menu "Créer SFX" permettant de créer une archive autoextractible et de l'uploader sur un serveur FTP
* Suppression de la fonction "Envoyer Rapport"
* Ajout d'un bouton "Compléter rapport"
* Ajout de la possibilité de sauvegarde des rapports sur FTP
* Meilleure acceptation par les antivirus grâce à la compilation du programme en 64 bits (la version 32 bits est toujours disponible)

[Version 0.4.0]
* Nettoyage de disque pour désinfection
* Nettoyage des navigateurs
* Enregistrement du rapport quand BAO utilisé sur partage

[Version 0.3.1]
* Réecriture du code
* Installation des pilotes
* Amélioration des mises à jour de Windows
* Ajout du test de stabilité
* Bouton de copie de BAO sur support externe
* Bouton de réinitialisation

[Version 0.2.4]
* Case à cocher permettant la désactivation de Windows Update
* Proposition de nettoyage de disque si espace faible
* Nettoyage inscrit qu'une fois dans le rapport
* Suppression des programmes au démarrage de bao (taskmgr)
* Affichage de la version de Windows
* Affichage de la date de premier lancement de bao sur le pc
* Correction d'erreurs dans WU
* BAO ne se lance pas s'il est déjà lancé
* Modification des batchs mbam et roguekiller pour qu'ils s'installent sur le pc et non sur le partage réseau

[Version 0.2.3]
* Corrections désinstallation du Bureau Distant
* Synchonisation horloge
* Vérification si une nouvelle version est disponible
* Ajout journal d'évènements dans les liens

[Version 0.2.2]
* Installation auto: Chocolatey n'est pas réinstallé à chaque lancement
* Il est possible de supprimer un programme de désinfection après le redémarrage de l'ordi
* Possibilité d'enlever le gestionnaire des tâche au démarrage dans le fichier config.ini
* Correction dans planification WSUS Offline

[Version 0.2.1]
* Ajout de WSUS Offline
* Correction sur installation automatique
* Ajout d'un test de débit dans les liens
* Ajout menu "ouvrir dossier rapport" dans Configuration
* Amélioration création fichier config.ini

[Version 0.2.0]
* Ajout de la fonction de sauvegarde
* Suppression Taux d'erreur en lecture
* Ajout d'un test de débit dans les liens
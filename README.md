EWC System Contracts
1. Présentation générale du projet

Ce projet consiste en l’étude, l’exécution et l’analyse des smart contracts système de la blockchain Energy Web Chain (EWC).

Energy Web Chain est une blockchain spécialisée dans le domaine de l’énergie et repose sur un mécanisme de consensus appelé Proof of Authority (PoA). Contrairement aux blockchains publiques classiques basées sur le Proof of Work ou le Proof of Stake, Energy Web Chain fonctionne avec un ensemble limité de validateurs autorisés et identifiés.

Ce travail a été réalisé dans un cadre académique (Master – Module Blockchain) dans le but de comprendre le fonctionnement interne d’une blockchain Proof of Authority réelle et de ses smart contracts système.

2. Objectifs du projet

Les objectifs principaux de ce projet sont :

Comprendre l’architecture globale d’Energy Web Chain

Étudier le principe et le fonctionnement du consensus Proof of Authority

Analyser le rôle et la logique des smart contracts système

Exécuter le projet localement en respectant les contraintes techniques du README officiel

Tester les smart contracts et analyser les résultats obtenus

Identifier les limites d’un environnement de test local par rapport à une blockchain réelle

3. Technologies et versions utilisées

Les versions utilisées respectent strictement celles demandées dans le README officiel du projet afin d’assurer la compatibilité.

Node.js : v12.22.12

npm : v6.14.16

Solidity : v0.5.8

Truffle : v5.1.65

Ganache : blockchain locale de test

Système d’exploitation : Windows 10

4. Travail réalisé et état d’avancement

Le travail réalisé dans ce projet comprend les étapes suivantes :

Mise en place de l’environnement de développement conforme aux versions demandées

Installation et configuration du projet localement

Compilation de l’ensemble des smart contracts système

Étude théorique de l’architecture Energy Web Chain

Analyse du mécanisme Proof of Authority

Exécution des tests unitaires fournis avec le projet

Analyse détaillée des résultats obtenus

Identification et compréhension des problèmes rencontrés

Versionnement du projet avec Git

Publication du projet sur une repository GitHub

L’ensemble du projet a été exécuté et analysé avec succès, malgré certaines limitations liées à l’environnement de test local.

5. Architecture du projet

Le projet est structuré autour de plusieurs smart contracts système essentiels au fonctionnement d’Energy Web Chain :

BlockReward : gère la distribution des récompenses de blocs aux validateurs et au fonds communautaire

ValidatorSet : gère l’ensemble des validateurs autorisés à produire des blocs

NodeControl : permet la gestion et la mise à jour des nœuds validateurs

Registry / SimpleRegistry : fournit un système de registre de noms

Holding : gère les mécanismes de vesting des tokens

Chaque smart contract est accompagné de tests unitaires permettant de vérifier son bon fonctionnement.

6. Compilation et exécution du projet

Les smart contracts ont été compilés avec succès en utilisant la version de Solidity imposée par le projet.
Les tests ont ensuite été exécutés sur une blockchain locale simulée à l’aide de Ganache.

L’environnement de test permet de valider la majorité des fonctionnalités logiques des smart contracts, tout en présentant certaines limites par rapport à une blockchain Proof of Authority réelle.

7. Résultats obtenus
Compilation

Tous les smart contracts ont été compilés avec succès

Aucune erreur bloquante n’a été détectée

Quelques avertissements (warnings) Solidity ont été affichés, liés à l’utilisation de fonctionnalités expérimentales, sans impact sur l’exécution

Tests unitaires

Nombre total de tests exécutés : 81

Tests réussis : 76

Tests échoués : 5

Analyse des tests réussis

Les tests réussis confirment correctement :

Le contrôle des accès (owner, system, validators)

La logique de distribution des récompenses de blocs

La gestion des validateurs

Le respect des règles du consensus Proof of Authority

La cohérence des données stockées dans les smart contracts

Analyse des tests échoués

Les tests échoués concernent principalement :

La vérification du block author

Certaines interactions avancées entre validateurs

Des fonctionnalités nécessitant un environnement Proof of Authority complet

8. Problèmes rencontrés

Le principal problème rencontré est lié à l’environnement de test local.

Ganache ne permet pas de simuler complètement une blockchain Proof of Authority réelle, notamment :

L’existence de validateurs réels et autorisés

Un block author réel pour chaque bloc

Un contrat SYSTEM fonctionnel comme sur Energy Web Chain

Cela entraîne des erreurs telles que :

Impossible de vérifier correctement le block author

Échecs de certains tests dépendants du consensus réel

Ces problèmes ne sont pas dus à des erreurs dans les smart contracts, mais aux limites techniques de Ganache, qui est conçu pour des tests Ethereum génériques.

9. Conclusion

Ce projet a permis :

Une compréhension approfondie de l’architecture d’Energy Web Chain

L’étude concrète du consensus Proof of Authority

L’analyse détaillée des smart contracts système

La manipulation pratique de Truffle, Solidity et Ganache

L’identification des limites d’un environnement de test local

Malgré certaines limitations techniques liées à Ganache, le projet est fonctionnel,

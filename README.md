# Vencord Setup

Installation de **Vencord** avec le plugin **NitroSniper**.

## 📥 Downloads

* Node.js : https://nodejs.org/en
* Git for Windows : https://git-scm.com/download/win

## 🛠️ Installation

Ouvre **CMD** ou **PowerShell**, puis exécute les commandes suivantes :

```bash
cd C:\Users\NOM_USER\Documents

git clone https://github.com/Vendicated/Vencord.git

cd Vencord

npm i -g pnpm

pnpm i

mkdir src\userplugins
```

> Remplace `NOM_USER` par ton nom d'utilisateur Windows.

## 📦 Installation du plugin

Clone ton dépôt directement dans le dossier `userplugins` :

```bash
cd src\userplugins

git clone https://github.com/Himxka/ScriptAutoRedeem.git
```

Le plugin sera alors situé dans :

```text
Vencord/
└── src/
    └── userplugins/
        └── NitroSniper/
```

## 🔨 Build & Injection

Retourne à la racine du dossier Vencord :

```bash
cd ..\..

pnpm build

pnpm inject
```

Attends que les deux commandes se terminent correctement.

## ⚙️ Configuration Discord

Une fois l'installation terminée :

1. Ouvre Discord.
2. Ouvre les **Paramètres utilisateur**.
3. Va dans les paramètres **Vencord**.
4. Active **Nitro Sniper** si nécessaire.
5. Redémarre Discord.

## 📌 Commandes complètes

Si tu veux tout faire rapidement, voici toutes les commandes à exécuter dans l'ordre :

```bash
cd C:\Users\NOM_USER\Documents

git clone https://github.com/Vendicated/Vencord.git

cd Vencord

npm i -g pnpm

pnpm i

mkdir src\userplugins

cd src\userplugins

git clone https://github.com/Himxka/ScriptAutoRedeem.git NitroSniper

cd ..\..

pnpm build

pnpm inject
```

## ⚠️ Notes

* Remplace `NOM_USER` par ton nom d'utilisateur Windows.
* Utilise de préférence la version de **pnpm demandée par le projet Vencord**.
* Les commandes `pnpm build` et `pnpm inject` doivent être exécutées depuis la racine de `Vencord`.
* Vérifie la licence et les conditions d'utilisation de Vencord et des plugins avant de les utiliser.

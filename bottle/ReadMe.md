## Étape 1 – Installer Bottle

Si Bottle n'est pas encore installé sur votre machine, installez-le via pip :

    pip install bottle

💡 Conseil : assurez-vous que Python et pip sont bien installés et accessibles depuis votre terminal.

---

## Étape 2 – Créer la structure du projet

Organisez votre projet selon une structure de fichiers claire. Par exemple :

    mon_application/
    ├── app.py
    ├── static/
    │   ├── css/
    │   │   └── style.css
    │   └── js/
    │       └── script.js
    └── views/
        └── index.tpl

💡 Conseil : respectez cette arborescence pour que les chemins définis dans le code ci-dessous fonctionnent correctement.

---

## Étape 3 – Écrire le code de l'application

Créez le fichier `app.py` à la racine du projet et ajoutez-y le code suivant :

    from bottle import Bottle, run, template, static_file

    app = Bottle()

    @app.route('/')
    def index():
        return template('index')

    @app.route('/static/<filepath:path>')
    def server_static(filepath):
        return static_file(filepath, root='./static')

    if __name__ == '__main__':
        run(app, host='localhost', port=8080, debug=True)

Explication :
- La route `/` renvoie le modèle `index.tpl` situé dans le dossier `views/`.
- La route `/static/<filepath:path>` sert les fichiers statiques (CSS, JS, images…) depuis le dossier `static/`.
- Le paramètre `debug=True` active le mode debug, pratique en développement (à désactiver en production).

---

## Étape 4 – Écrire le modèle

Créez le fichier `views/index.tpl` avec le contenu suivant :

    <!DOCTYPE html>
    <html lang="fr">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Mon application</title>
        <link rel="stylesheet" href="/static/css/style.css">
    </head>
    <body>
        <h1>Bienvenue sur ma page !</h1>
        <script src="/static/js/script.js"></script>
    </body>
    </html>

💡 Conseil : l'attribut `lang="fr"` indique que le contenu de la page est en français, ce qui améliore l'accessibilité et le référencement.

---

## Étape 5 – Ajouter les fichiers CSS et JS

Placez vos fichiers de style et de script dans les répertoires correspondants du dossier `static/`.

Fichier `static/css/style.css` :

    body {
        background-color: #f0f0f0;
        font-family: Arial, sans-serif;
    }

    h1 {
        color: #333;
    }

Fichier `static/js/script.js` :

    console.log('Script chargé.');

---

## Étape 6 – Exécuter l'application

Lancez l'application depuis le terminal, à la racine du projet :

    python app.py

Ouvrez ensuite votre navigateur à l'adresse http://localhost:8080/.

Vous devriez voir s'afficher le message « Bienvenue sur ma page ! », avec le style CSS appliqué et le message `Script chargé.` visible dans la console du navigateur (touche F12).

---

## 🎉 Félicitations !

Vous disposez maintenant d'une application web fonctionnelle basée sur le framework Bottle, intégrant des fichiers CSS et JS. Vous pouvez dès à présent l'enrichir en ajoutant de nouvelles routes, d'autres pages ou en améliorant le design.

Pistes d'amélioration :
- Ajouter plusieurs routes et vues (par exemple `/contact`, `/about`).
- Utiliser des templates avec des variables dynamiques passées depuis Python.
- Structurer le code avec des blueprints pour les projets plus volumineux.
- Désactiver le mode debug avant un déploiement en production.

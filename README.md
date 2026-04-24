# Veille-technologie
import feedparser
from datetime import datetime

# Définissez ici vos sources (Flux RSS) pour chaque thème
FEEDS = {
    "Sécurité des Réseaux": [
        "https://feeds.feedburner.com/TheHackersNews",
        "https://www.cert.ssi.gouv.fr/feed/" # CERT Français
    ],
    "Vulnérabilité sur Infrastructure": [
        "https://www.bleepingcomputer.com/feed/",
        "https://www.cisa.gov/uscert/ncas/alerts.xml" # Alertes CISA
    ],
    "Automatisation & Ticketing": [
        "https://www.reddit.com/r/devops/.rss", # Reddit DevOps (très axé automatisation)
        "https://zapier.com/blog/feeds/latest/" # Blog Zapier (automatisation)
        # Vous pourrez ajouter le flux RSS du blog de votre outil de ticketing (Jira, ServiceNow, etc.)
    ]
}

# Structure HTML de base avec un peu de CSS pour rendre le site joli
html_content = f"""
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ma Veille Technologique</title>
    <style>
        body {{ font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; margin: 0; padding: 20px; background-color: #f8f9fa; color: #333; }}
        .container {{ max-width: 900px; margin: auto; }}
        h1 {{ text-align: center; color: #2c3e50; font-size: 2.5em; margin-bottom: 5px; }}
        .update-time {{ text-align: center; color: #7f8c8d; margin-bottom: 40px; font-style: italic; }}
        .category {{ background: #ffffff; padding: 25px; margin-bottom: 30px; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); }}
        h2 {{ color: #2980b9; border-bottom: 2px solid #ecf0f1; padding-bottom: 10px; margin-top: 0; }}
        ul {{ list-style-type: none; padding: 0; }}
        li {{ margin-bottom: 15px; line-height: 1.4; }}
        a {{ text-decoration: none; color: #2c3e50; font-weight: 600; font-size: 1.1em; }}
        a:hover {{ color: #e74c3c; }}
        .date {{ display: block; font-size: 0.85em; color: #95a5a6; margin-top: 3px; }}
    </style>
</head>
<body>
    <div class="container">
        <h1>Ma Veille Technologique</h1>
        <p class="update-time">Mise à jour automatique le : {datetime.now().strftime("%d/%m/%Y à %H:%M")}</p>
"""

# Parcours des flux et extraction des 5 derniers articles de chaque source
for category, urls in FEEDS.items():
    html_content += f'<div class="category">\n<h2>{category}</h2>\n<ul>\n'
    for url in urls:
        try:
            feed = feedparser.parse(url)
            for entry in feed.entries[:5]: # On prend les 5 articles les plus récents
                # Nettoyage de la date si disponible
                date_pub = entry.get("published", entry.get("updated", "Date inconnue"))
                html_content += f'<li><a href="{entry.link}" target="_blank">{entry.title}</a> <span class="date">{date_pub}</span></li>\n'
        except Exception as e:
            html_content += f'<li><em>Erreur lors de la lecture de la source : {url}</em></li>\n'
    html_content += '</ul>\n</div>\n'

html_content += """
    </div>
</body>
</html>
"""

# Création du fichier index.html
with open("index.html", "w", encoding="utf-8") as f:
    f.write(html_content)

print("Site de veille généré avec succès dans index.html !") 
name: Mise à jour quotidienne de la veille

on:
  schedule:
    # S'exécute tous les jours à 6h00 du matin (heure UTC)
    - cron: '0 6 * * *'
  workflow_dispatch: # Permet de lancer l'action manuellement depuis GitHub

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Récupération du code
        uses: actions/checkout@v3

      - name: Installation de Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.x'

      - name: Installation des dépendances
        run: pip install feedparser

      - name: Génération de la page HTML
        run: python build.py

      - name: Commit et Push vers GitHub
        run: |
          git config --global user.name 'github-actions[bot]'
          git config --global user.email 'github-actions[bot]@users.noreply.github.com'
          git add index.html
          # On commit seulement s'il y a des changements
          git commit -m "Mise à jour quotidienne de la veille tech" || echo "Aucun changement à commiter"
          git push

# 🚀 My Facture - SONEDE Tunis

[![Django](https://img.shields.io/badge/Django-4.2.7-092E20?style=flat&logo=django)](https://www.djangoproject.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat&logo=bootstrap)](https://getbootstrap.com/)
[![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat&logo=python)](https://www.python.org/)

## 🎯 Description
"My Facture" est une application web développée en stage à la SONEDE (Tunis) pour gérer les factures d'eau. Pushée sur GitHub le 27 octobre 2025, elle permet :
- **Affichage des Factures** : Cartes Bootstrap avec statut (payée/non payée).
- **Dashboard** : Graphiques Plotly montrant la consommation d'eau (m³ par mois).
- **Backend** : Django avec modèles et vues sécurisées.

## ✅ Fonctionnalités Actuelles
- Interface responsive (Bootstrap 5)
- Dashboard Plotly interactif
- Gestion factures (Django ORM)

## ⏳ En Cours
- Intégration Flouci API (70%)
- Alertes automatiques (30%)

## 🛠️ Technos
- Django, Python, Bootstrap, Plotly, SQLite

## 🚀 Installation
```bash
git clone https://github.com/[ton-username]/my-facture.git
cd my-facture
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

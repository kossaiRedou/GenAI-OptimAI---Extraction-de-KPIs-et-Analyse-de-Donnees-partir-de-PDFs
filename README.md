# OptimAI : extraire la rémunération des dirigeants des Documents d'enregistrement universel avec un LLM
 
Prototype réalisé pour un consultant indépendant. Son métier : lire les **Documents d'enregistrement universel (DEU)** des sociétés du CAC 40, le rapport réglementaire annuel déposé auprès de l'AMF, pour en tirer la gouvernance et la rémunération des dirigeants. Il revend ces données à des entreprises qui calibrent la rémunération de leurs propres cadres.
 
**Le problème** : un DEU fait plusieurs centaines de pages, et la lecture se faisait à la main, document par document.
 
**L'objectif du prototype** : valider qu'un pipeline OCR + LLM peut extraire automatiquement les indicateurs utiles.
 
## Pipeline
 
```mermaid
flowchart LR
    A[DEU en PDF] --> B{Texte extractible ?}
    B -->|oui| C[Extraction du texte<br/>pypdf, pdfplumber]
    B -->|non : PDF scanné| D[OCR<br/>pdf2image + Tesseract]
    C --> E[Filtrage des passages<br/>mots-clés et regex par KPI]
    D --> E
    E --> F[LLM Gemini<br/>synthèse par KPI]
    F --> G[Indicateurs par société]
```
 
1. **Schéma des KPIs** (`KPIs.ipynb`, `KPIs.json`) : conseils et comités, nombre d'administrateurs, enveloppe totale, rémunération fixe et variable du président et des membres, fréquence des réunions.
2. **Type de PDF** (`PdfType.ipynb`) : un PDF sans texte extractible est un scan ; il passe par l'OCR en français.
3. **Extraction et filtrage** (`gabithExtract.ipynb`) : seuls les passages pertinents pour chaque KPI sont envoyés au LLM. Cela réduit la taille du contexte, le coût et la consommation de quota.
4. **Synthèse** : Gemini résume chaque KPI à partir des passages retenus, avec des pauses pour respecter les quotas de l'API.
 
Exemple de résultat sur un document de test : rémunération fixe annuelle de 1 030 000 € et part variable de 0 à 120 % du fixe.
 
## Stack
 
Python · Jupyter · pypdf · pdfplumber · pdf2image · Tesseract (pytesseract) · OpenCV · Pandas · API Google Gemini
 
## Limites du prototype et prochaines étapes
 
| Limite actuelle | Amélioration prévue |
|---|---|
| Sortie en texte libre | Sortie JSON imposée, conforme au schéma `KPIs.json`, validée avec Pydantic |
| Filtrage par mots-clés, qui peut rater des passages | RAG : découpage, embeddings et recherche hybride pour retrouver les passages par le sens |
| Pas de traçabilité des chiffres | Citation de la page source pour chaque valeur extraite |
| Qualité non mesurée | Jeu de DEU annotés à la main : exactitude par champ et recall de la recherche |
| Notebooks | Script ou API (FastAPI) pour traiter tout le CAC 40 en lot |
| Modèle `gemini-pro` | Migration vers un modèle Gemini actuel |
 
## Installation
 
```bash
pip install -r requirements.txt
```
 
Tesseract (avec la langue française) et Poppler doivent être installés sur la machine pour l'OCR.
 
Définir la clé d'API dans une variable d'environnement (jamais dans le code) :
 
```bash
export GOOGLE_API_KEY=...
```
 
## Structure
 
```
KPIs.ipynb            définition du schéma des KPIs
KPIs.json             schéma exporté
PdfType.ipynb         détection des PDF scannés et OCR
gabithExtract.ipynb   extraction, filtrage et synthèse par le LLM
```
 

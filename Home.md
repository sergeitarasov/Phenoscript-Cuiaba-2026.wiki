# Welcome to Phenoscript Workshop!

<p align="left">
  <img src="https://raw.githubusercontent.com/sergeitarasov/PhenoScript/main/phenospy.png" width="200" title="Phenospy logo">
  <img src="https://raw.githubusercontent.com/sergeitarasov/vscode-phenoscript/main/icon.png" width="200" title="Phenoscript logo">
</p> 

## Workshop Plan

- Set up the PhenoScript environment for writing descriptions (VS Code)
- Install the Phenospy Python package for converting descriptions into natural language
- Explore semantic descriptions and ontology structure


## Setting up PhenoScript in VS Code

If you only want to write PhenoScript descriptions (without converting them into hyperlinked text), you only need to install VS Code and the PhenoScript extension.

Detailed instructions are available here:  
https://github.com/diegosasso/workshop_ISH2023/wiki/Configure-Phenoscript-VS-Code

### Getting started

1. Download the GitHub repository for this workshop [here](https://github.com/sergeitarasov/Phenoscript-Cuiaba-2026) (click the green **Code** button)

2. Configure the file `main/phs-config.yaml`:
   - Open it in VS Code
   - Add project authors
   - Add a short project title

3. You are now ready to start writing PhenoScript.

An example description is available at:  
`phenotypes/grebennikovius_descriptions.phs`

Before starting, take some time to read the introduction to the PhenoScript language:  
https://github.com/sergeitarasov/PhenoScript/wiki/Introduction-to-Phenoscript-Language


## Setting up Phenospy (Python)

To generate hyperlinked natural language descriptions (HTML or Markdown), you also need:

- Python: https://www.python.org/downloads/
- pip: https://pypi.org/project/pip/
- Phenospy: https://github.com/sergeitarasov/PhenoScript

Detailed installation instructions are available here:  
https://github.com/diegosasso/workshop_ISH2023/wiki/Install-Phenospy


## Exploring the Semantic Description

Install Protégé to explore ontology files:  
https://protege.stanford.edu/

Open the generated ontology file:  
`output/grebennikovius-final.ttl`

This allows you to inspect the graph structure of your data.

### Recommended exercise

To become familiar with ontologies, complete the Pizza Ontology tutorial:  
https://www.michaeldebellis.com/post/new-protege-pizza-tutorial

> Note: This tutorial is highly recommended but may take several hours.


## 📚 Extra Links

- https://github.com/diegosasso/workshop_ISH2023/wiki/General-Concept — Intro to ontologies and key concepts  
- https://bdj.pensoft.net/article/121562/ — Grebennikovius paper  
- https://github.com/sergeitarasov/PhenoScript/wiki/Introduction-to-Phenoscript-Language — PhenoScript syntax  
- https://github.com/sergeitarasov/PhenoScript/wiki — PhenoScript wiki and exercises  
- https://github.com/g-montanaro/phenoscript_grebennikovius — Additional examples  
- https://protege.stanford.edu/ — Protégé ontology editor  


## Funding and Sponsorship

- Academy of Finland (grants: 346294 and 339576)
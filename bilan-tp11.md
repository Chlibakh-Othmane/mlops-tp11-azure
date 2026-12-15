# Bilan du TP11 : MLOps dans le cloud Azure

## Parcours suivi
- Parcours : A (Azure for Students) jusqu'a l'etape A5, puis B (local) pour les etapes restantes
- Si A : region utilisee = germanywestcentral    etape(s) basculee(s) en parcours B = A5 a A9 (job, registre, endpoint, bleu / vert, surveillance)
- Regions autorisees par la strategie "Allowed resource deployment regions" : spaincentral, germanywestcentral, denmarkeast, norwayeast, austriaeast (ni francecentral ni westeurope)
- Quota releve (identique dans les 5 regions) : Standard DSv2 Family vCPUs = 0 / 4, Total Regional vCPUs = 0 / 6
- Erreur bloquante a l'etape A5 (deux essais, job foret-300-12) :
  ServiceError 503 "Service unavailable while trying to connect to the container registry" (ContainerRegistryNotAvailable)
  Cause trouvee avec az acr check-health : AADSTS500014 "The service principal for resource
  'https://containerregistry.azure.net' is disabled" dans le tenant de l'ecole. Azure ML ne peut donc
  ni construire l'image du job ni celle du point de terminaison : reglage de l'administrateur du tenant.

## Partie commune
| Mesure                         | Valeur |
|--------------------------------|--------|
| F1 en local (modele v1)        | 0.8636 |
| Mme Benali en local (v1)       | 0.8899 |
| verifier_yaml.py : fichiers OK |  8 / 8 |

## Deploiement
| Mesure                                  | Valeur |
|-----------------------------------------|--------|
| Mme Benali via le point de terminaison  | 0.8899 (repartiteur local, port 5010) |
| Mme Benali via le deploiement vert (v2) | 0.8917 |
| 200 appels a 90 / 10 : bleu / vert      | 181 / 19 |
| Latence mediane vue du client           | 80 ms (200 appels) |

## Couts (parcours A) ou equivalent (parcours B)
- Estimation couts.py pour la seance : 1.36 USD (1.4 % du credit)
- Cout releve dans Cost Management (A, quand il apparait) : ... USD (aucun calcul n'a tourne : jobs en echec avant l'attribution d'un noeud)
- Ressources supprimees (A) : az group list ne montre plus rg-tp-mlops : oui
- Services arretes (B) : MLflow, bleu, vert, routeur : oui

## Difficultes rencontrees et solutions
- Regions francecentral / westeurope interdites par la strategie de l'abonnement : choix de germanywestcentral.
- Fournisseurs de ressources non enregistres sur l'abonnement neuf (az vm list-usage vide) :
  az provider register pour Compute, MachineLearningServices, Cdn, PolicyInsights, Storage, KeyVault,
  ContainerRegistry, Insights, OperationalInsights, Network, ContainerInstance.
- Quota DSv2 limite a 4 coeurs : le cluster DS3_v2 passe, mais un deploiement DS3_v2 (8 coeurs reserves)
  ne passe pas ; prevu : variante DS2_v2 pour le bleu, et repartition 90 / 10 au parcours B.
- Registre de conteneurs inaccessible (AADSTS500014, tenant de l'ecole) : bascule au parcours B pour
  A5 a A9, puis suppression immediate du groupe rg-tp-mlops (A10).
- Montant -5 accepte (0.0011) : aucune verification des bornes dans le service.

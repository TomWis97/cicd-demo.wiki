# Het proces dat doorlopen wordt voor de installatie van de pipeline.
De ontwikkelaar moet zelf een paar onderdelen voorbereiden voor het uitvoeren van de pipeline:
- Een project maken voor Jenkins.
- Een project maken voor acceptatie.
- Een project maken voor productie.
- Jenkins toegang geven tot de projecten.
- De standaard Jenkins template uitrollen binnen het eerste project.

Vervolgens kan met `oc create` de development-pipeline.yml uitgerold worden. Dit geeft Jenkins informatie over de pipeline die het moet gaan uitrollen, samen met een verwijzing waar alle code van de pipeline en applicatie staan.
De Git repository wordt gedownload en de Jenkinsfile wordt geïmporteerd. Deze Jenkinsfie beschrijft de pipeline. De Jenkinsfile verwijst ook weer naar de Deployment configs in de git repository.

Op het moment dat de pipeline wordt uitgevoerd, zal Jenkins de build- en deployement configs in OpenShift aanmaken.

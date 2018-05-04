# Stages van de pipeline
Welke stappen worden er doorlopen bij deze pipeline?

1. Controleren of de BuildConfig bestaat in `cicd-demo` en zo niet aanmaken.
1. Nieuwe image bouwen.
1. Uitrollen binnen het `cicd-demo` project.
1. Controleren of de DeploymentConfig bestaat in het `testing` project en zo niet aanmaken.
1. Eerder gebouwde image taggen, zodat deze beschikbaar is voor het `testing` project.
1. Uitrollen binnen het `testing` project.
1. Vragen om toestemming. (Nu kan een ontwikkelaar handmatig testen.)
1. Controleren of de DeploymentConfig bestaat in het `production` project en zo niet aanmaken.
1. Eerder gebouwde image taggen, zodat deze beschikbaar is voor het `production` project.
1. Uitrollen binnnen het `production` project.

# demarrage du projet

## builder l'image api-node
docker build -t api-node ./api

## demarrer les conteneurs
docker-compose up -d

## résultats attendus
- localhost:3000/products -> liste des produits
- localhost:9090 -> prometheus
- localhost:3001 -> grafana admin/admin
We deploy using Docker containers. The corresponding Dockerfiles and docker-compose files are available in the repository. When having to start the application locally, use `docker-comppose up -d` in the file of the docker compose file. To stop the locally executed containers do `docker-compose down.`

Then we configured a resource group in Azure right from the starting page and added a container registry.

When wanting to update the registry, you must [install the azure CLI tool](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli). Then run `az login` and `az acr login --name acrmanual`. This authenticates you to access to registry generally. You also need to allow/enable Docker: `docker login acrmanual.azurecr.io`.
To do so, you need a username and password. Get them from the access key page of the container registry [here](https://portal.azure.com/#@kfwchallenge.onmicrosoft.com/resource/subscriptions/f7ec6c59-ce5b-49ef-9793-3bf6d7655126/resourceGroups/cloudburst-rg-manual/providers/Microsoft.ContainerRegistry/registries/acrmanual/accessKey). The registry name is the username requested by the docker CLI tool. The requested password is at the bottom.

Finally, you can build the images using
```bash
docker compose build 
```

and push the images to the container registry using
```bash
docker push acrmanual.azurecr.io/frontend
docker push acrmanual.azurecr.io/api
docker push acrmanual.azurecr.io/mongo-seed

```

To pull the latest image from the container registry, use ```pull``` instead of ```push```.

If you need to build the images cross-platform and upload to the registry. To enable cross-platform building, run `docker buildx create --use`. To build the cross-platform images and push to the registry with
```bash
docker buildx bake --set mongo-seed.platform=linux/amd64,linux/arm64 --set api.platform=linux/amd64,linux/arm64 --set frontend.platform=linux/amd64,linux/arm64 --push
```
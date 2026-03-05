export GH_USERNAME='hanneslindqvist'
export GH_TOKEN='Add token here'
export GH_IMAGE_NAME='hello-world'
export GH_VER='1.0.0'
export GH_TAGNAME='ghcr.io/hanneslindqvist/hello-world:latest'

echo $GH_TOKEN | docker login ghcr.io -u $GH_USERNAME --password-stdin

docker tag hello-world:latest $GH_TAGENAME

docker push $GH_TAGNAME

To connect to a specific repo
LABEL org.opencontainers.image.source https://github.com/OWNER/REPO
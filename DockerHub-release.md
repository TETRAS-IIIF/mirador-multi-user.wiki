# How to release on dockerHub
    - cd ./frontend
    - Sign in with your Docker account
    - Create an image repository on Docker Hub
    - Build the container image with : docker build --build-arg VITE_BACKEND_URL="https://arvest-dev-backend.tetras-libre.fr" -t tetraslibre/mmu-frontend .

    Push the image to Docker Hub
    - `docker push tetraslibre/mmu-frontend:latest` 
For more informations go to : https://docs.docker.com/guides/getting-started/build-and-push-first-image/
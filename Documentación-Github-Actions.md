<p align="center">
  <img src="https://zer0beat.cloud/deploy-images-on-dockerhub-with-github-actions/banner.png" alt="Texto alternativo de la imagen">
</p>


# Github Actions

### Objetivos de la implementación:

Se necesita implementar la subida automática del container a google cloud y además pasar por varios procesos en los cuales se analice el código, se ejecuten test y realicen validaciones entes de subir el código a las ramas correspondientes como development y main.

### Documentaciones y tutoriales para iniciar:

- Documentación oficial Github Actions:
[[Documentación de GitHub Actions - Documentación de GitHub](https://docs.github.com/es/actions)]

- Inicio Rapido con Github Actions:
[[Guía de inicio rápido para GitHub Actions - Documentación de GitHub](https://docs.github.com/es/actions/quickstart)]

- Marketplace de github Actions:
[[GitHub Marketplace · to improve your workflow](https://github.com/marketplace)]

- Documentación Google Cloud con Github Actions:
[[Deploy to Cloud Run with GitHub Actions | Google Cloud Blog](https://cloud.google.com/blog/products/devops-sre/deploy-to-cloud-run-with-github-actions/)]

- Tutorial Github Actions:

<a href="https://www.youtube.com/watch?v=sIhm4YOMK6Q&list=PL9UucmB8esOHhVG29vt0N-IBiWXuabefl&index=1&t=5034s&pp=gAQBiAQB">
  <img src="https://i.ytimg.com/vi/sIhm4YOMK6Q/hq720.jpg?sqp=-oaymwEcCNAFEJQDSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLDpBiylac7m7T2aqv9dBDLRo7GiPw" alt="📚 GitHub Actions TUTORIAL Desde Cero - Integración continua (CI/CD) gratis y fácil 🚀" width="400">
</a>


### Explicaciones del flujo de subida a Google Cloud ☁️:

- Flujo de ejemplo: [[Python_GCP/.github/workflows/poc_deploy.yml at main · Carlos-maldonado578/Python_GCP](https://github.com/Carlos-maldonado578/Python_GCP/blob/main/.github/workflows/poc_deploy.yml)]

Autenticación de google cloud:

```yaml
        - name: 'Google auth'
          id: 'auth'
          uses: 'google-github-actions/auth@v1'
          with:
            credentials_json: '${{ secrets.SECRET_PYTHON }}'
```

Configuraciones de Docker para google cloud y subir la imagen a Artifact Registry:

```yaml
        - name: Configure Docker Client
          run: gcloud auth configure-docker us-central1-docker.pkg.dev --quiet

        - name: Build and Push Docker Image
          uses: docker/build-push-action@v5
          with:
            context: .
            push: true
            tags: ${{env.IMAGE_TAG}}
```

Subida desde google artifact registry a Google cloud run:

```yaml
        - name: Deploy Google Cloud Run
          uses: google-github-actions/deploy-cloudrun@v2
          with:
            service: ${{env.PROJECT_ID}}
            image: '${{env.REGION}}-docker.pkg.dev/${{env.PROJECT_ID}}/${{env.REPO}}/${{env.IMAGE_NAME}}'
```

- Permisos que debe tener google cloud run:

![image](https://github.com/Carlos-maldonado578/Python_GCP/assets/71195669/6a987012-3f28-4108-bad4-cab26a468a56)

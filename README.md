# 🚀 Getting started with Strapi

Strapi comes with a full featured [Command Line Interface](https://docs.strapi.io/dev-docs/cli) (CLI) which lets you scaffold and manage your project in seconds.

### `develop`

Start your Strapi application with autoReload enabled. [Learn more](https://docs.strapi.io/dev-docs/cli#strapi-develop)

```
npm run develop
# or
yarn develop
```

### `start`

Start your Strapi application with autoReload disabled. [Learn more](https://docs.strapi.io/dev-docs/cli#strapi-start)

```
npm run start
# or
yarn start
```

### `build`

Build your admin panel. [Learn more](https://docs.strapi.io/dev-docs/cli#strapi-build)

```
npm run build
# or
yarn build
```

## ⚙️ Deployment

This Strapi CMS is deployed to a Kubernetes cluster using GitOps with ArgoCD.

### Deployment Workflow

1. **Push to `main` branch** → Triggers GitHub Actions workflow
2. **Build Docker image** → Creates and pushes image to GitHub Container Registry (GHCR)
3. **ArgoCD sync** → Automatically detects new image and deploys to k8s cluster

### Manual Deployment

No manual deployment needed! ArgoCD continuously monitors the [app-of-apps repository](https://github.com/Davidcode2/app-of-apps) and automatically syncs changes.

### Image Tags

The CI/CD pipeline creates multiple tags:
- `latest` - Latest build from main branch
- `sha-<commit>` - Specific commit SHA for rollback capability
- `main` - Branch name tag

### Kubernetes Resources

Kubernetes manifests are managed in the [app-of-apps repository](https://github.com/Davidcode2/app-of-apps/tree/main/schluesselmomente-cms):
- Deployment (Strapi + PostgreSQL)
- Services
- Ingress (admin.schluesselmomente-freiburg.de)
- PersistentVolumeClaims
- ExternalSecrets (AWS Parameter Store)

### Secrets Management

Secrets are stored in AWS Parameter Store and synced to Kubernetes via External Secrets Operator. Required secrets:
- `/schluesselmomente/strapi/admin_jwt_secret`
- `/schluesselmomente/strapi/api_token_salt`
- `/schluesselmomente/strapi/app_keys`
- `/schluesselmomente/strapi/db/password`
- `/schluesselmomente/strapi/db/encryption_key`
- `/schluesselmomente/strapi/jwt_secret`
- `/schluesselmomente/strapi/transfer_token_salt`

## 📚 Learn more

- [Resource center](https://strapi.io/resource-center) - Strapi resource center.
- [Strapi documentation](https://docs.strapi.io) - Official Strapi documentation.
- [Strapi tutorials](https://strapi.io/tutorials) - List of tutorials made by the core team and the community.
- [Strapi blog](https://strapi.io/blog) - Official Strapi blog containing articles made by the Strapi team and the community.
- [Changelog](https://strapi.io/changelog) - Find out about the Strapi product updates, new features and general improvements.

Feel free to check out the [Strapi GitHub repository](https://github.com/strapi/strapi). Your feedback and contributions are welcome!

## ✨ Community

- [Discord](https://discord.strapi.io) - Come chat with the Strapi community including the core team.
- [Forum](https://forum.strapi.io/) - Place to discuss, ask questions and find answers, show your Strapi project and get feedback or just talk with other Community members.
- [Awesome Strapi](https://github.com/strapi/awesome-strapi) - A curated list of awesome things related to Strapi.

---

<sub>🤫 Psst! [Strapi is hiring](https://strapi.io/careers).</sub>

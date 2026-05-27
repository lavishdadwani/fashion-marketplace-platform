# Environment Strategy

- **dev**: Local development, debug logging, test data
- **staging**: Pre-production, real data, production-like environment
- **production**: Live environment, real users, full monitoring

Use `.env`, `.env.staging`, `.env.production` for environment variables. Never commit secrets to the repository.
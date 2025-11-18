# Architecture Overview

## Modularity
Each protocol is a plug-in:

class Provider {
    send(notification) {}
    validateToken() {}
    handleError() {}
}

Drivers can be dynamically registered.

## Scalability
- Workers scale horizontally
- Queue auto distributes jobs
- Stateless API

## Reliability
- Retries with exponential backoff
- Dead-letter queue
- Token invalidation
- Error classification module

## Security
- Secrets in .env
- APNs keys, FCM keys not stored in repo
- TLS everywhere (later in deployment stage)

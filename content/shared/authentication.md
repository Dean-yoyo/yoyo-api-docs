# Authentication

Authentication differs by API family.

## POS API
Uses request headers such as `id`, `password`, `apiClientVersion`, and `apiServerVersion`.

## CVS Issuer API
Uses `apiId` and `apiPassword`.

## VSP API
Uses `apiId` and `apiPassword`. Token Manager examples may also use `sha1Password`.

## Earn Gateway API
Uses partner-specific headers such as `apiKey` and `X-consumer-id`.

Keep credentials out of client-side applications.

# Environment Variables
- `HTTPS`: boolean; `true` to enable https, `false` to use http. (Default: `false`)
- `HTTPS_KEY_STORE_PATH`: The path to the java key store containing the SSL certificate to use. (Default: `/data/https/serverKeys.p12`)
- `HTTPS_KEY_STORE_TYPE`: The type of the java key store. Should be either `JKS` or `PKCS12`. (Default: `PKCS12`)
- `HTTPS_KEY_STORE_PASSWORD`: The password for the supplied key store.
- `HTTPS_VALIDATE_CERTS`: boolean; Specifies whether or not the KeyStore certificates should be validated (Default: `true`) (Note: set to `false` for self-signed certificates)

# Docker Volume
Mount your keys into the `/data/https` volume.

# Generating self-signed certificates

We've added a command to make it easier to get self-signed certificates and test HTTPS.

`docker run -it -v ~/https-test:/data/https paradoxical/cassieq gen-https password cassieq 30`

This will generate a self-signed certificate with subject `CN=cassieq` valid for 30 days, into a PCKS12 key store at `/data/https/serverKeys.p12` (note intermediate keys will also be generated there, unprotected)
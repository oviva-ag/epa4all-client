# Epa4All Rest Service

Small wrapper around the epa4all client library.

> [!CAUTION]
> The rest adapter does not support any authentication nor authorization. It must be used in a trusted environment, e.g.
> as a Kubernetes side-car or with a reverse proxy.

### API Specification

**[openapi.yaml](./src/main/resources/META-INF/openapi/openapi.yaml)**

#### Example

```shell
# Add a new FHIR document
curl -X 'POST' \
  'http://localhost:8080/documents' \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "insurant_id": "X110661675",
  "content_type": "application/fhir+xml",
  "content": "PEJ1bmRsZSB4bWxucz0iaHR0cDovL2...ZXNvdXJjZT4KICAgPC9lbnRyeT4KPC9CdW5kbGU+Cg=="
}'
```

### Run the Container

#### PU with jumphost
> [!WARNING]  
> This is the example for PRODUCTION. This is assumed to run in a trusted environment.
```shell
docker run --rm \
  -e 'EPA4ALL_KONNEKTOR_URI=https://10.156.120.103:443' \
  -e 'EPA4ALL_PROXY_ADDRESS=<my proxy IP address>' \
  -e 'EPA4ALL_CREDENTIALS_PATH=/credentials.p12' \
  -e 'EPA4ALL_CREDENTIALS_PASSWORD=<my password>' \
  -e 'EPA4ALL_AUTHOR_SPECIALTY=25^^^&1.3.6.1.4.1.19376.3.276.1.5.11&ISO' \
  -e 'EPA4ALL_ENVIRONMENT=PU' \
  -v './credentials.p12:/credentials.p12' \
  -p '127.0.0.1:8080:8080' \
  ghcr.io/oviva-ag/epa4all-rest-service:latest
```

#### RU with localhost - jumphost forwarded
```shell

# forward the ports from a jumphost to localhost
# assumes an HTTP forward proxy is running on the jumphost with access to the konnektor
ssh alice@jumphost.example.com \
  -L 3128:127.0.0.1:3128
  
# run the service against the RU
docker run --rm \
  -e 'EPA4ALL_KONNEKTOR_URI=https://10.156.145.103:443' \
  -e 'EPA4ALL_PROXY_ADDRESS=host.docker.internal' \
  -e 'EPA4ALL_CREDENTIALS_PATH=/credentials.p12' \
  -e 'EPA4ALL_ENVIRONMENT=RU' \
  -v './credentials.p12:/credentials.p12' \
  -p '127.0.0.1:8080:8080' \
  ghcr.io/oviva-ag/epa4all-rest-service:latest
```

### Container image

The image is based on Oviva's hardened [`java-21`](https://github.com/orgs/oviva-ag/packages/container/package/base-images%2Fjava-21) image (Distroless, Apache 2.0):

- It runs as the `nonroot` user (UID 65532) and has no shell. Mounted files such as `credentials.p12` must be readable by that user.
- Add JVM options with `JAVA_OPTIONS`, as before. `run-java.sh` is replaced by a launcher binary that reads the same variable.

## Configuration Options

| name                                    | description                                                                                                                     | default                                    |
|-----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| `EPA4ALL_LOG_LEVEL`*                    | Log level for the entire application.                                                                                           | `INFO`                                     |
| `EPA4ALL_ADDRESS`*                      | Address to bind the server to.                                                                                                  | `0.0.0.0`                                  |
| `EPA4ALL_PORT`*                         | Port to bind the server to.                                                                                                     | `8080`                                     |
| `EPA4ALL_MAX_BODY_MB`                   | Maximum accepted request body size in MiB, larger requests are rejected with `413`.                                              | `25`                                       |
| `EPA4ALL_KONNEKTOR_URI`*                | URI of the Konnektor to use, e.g. `https://10.1.2.3:443`.                                                                       |                                            |
| `EPA4ALL_KONNEKTOR_SERVERNAME`          | The servername of the Konnektor as used and validated in its TLS certificate.                                                   | `konnektor.konlan`                         | 
| `EPA4ALL_KONNEKTOR_TRUSTSTORE_PATH`     | The PKCS#12 keystore containing the TLS trust-anchors for the Konnektor server certificate.                                     | built-in trust-anchors from TSL            | 
| `EPA4ALL_KONNEKTOR_TRUSTSTORE_PASSWORD` | Password for the PKCS#12 truststore.                                                                                            | `changeit`                                 | 
| `EPA4ALL_PROXY_ADDRESS`*                | Address of the forward proxy infront of the Konnektor, e.g. `127.0.0.1`.                                                        |                                            | 
| `EPA4ALL_PROXY_PORT`*                   | Port of the forward proxy infront of the Konnektor.                                                                             | `3128`                                     | 
| `EPA4ALL_CREDENTIALS_PATH`*             | The PKCS#12 keystore containing the TLS client certificate to connect to the Konnektor.                                         | `./credentials.p12`                        | 
| `EPA4ALL_CREDENTIALS_PASSWORD`*         | The password of the PKCS#12 keystore containing the TLS client certificate.                                                     | `0000`                                     | 
| `EPA4ALL_WORKPLACE_ID`*                 | The workplace ID configured in the Konnektor.                                                                                   | `a`                                        | 
| `EPA4ALL_CLIENT_SYSTEM_ID`*             | The client system ID configured in the Konnektor.                                                                               | `c`                                        | 
| `EPA4ALL_MANDANT_ID`*                   | The mandant ID configured in the Konnektor.                                                                                     | `m`                                        | 
| `EPA4ALL_USER_ID`*                      | The user ID configured in the Konnektor.                                                                                        | `admin`                                    | 
| `EPA4ALL_ENVIRONMENT`*                  | The telematik environment, either RU, REF or PU.                                                                                | `PU`                                       |
| `EPA4ALL_TELEMETRY_OPTOUT`              | Basic telemetry to help with development.                                                                                       | `false`                                    | 
| `EPA4ALL_TELEMATIK_ID`                  | The telematik id of the SMC-B card                                                                                              |                                            | 
| `EPA4ALL_AUTHOR_SPECIALTY`              | The [author specialty OID](https://gemspec.gematik.de/docs/gemSpec/gemSpec_DM_ePA_EU-Pilot/gemSpec_DM_ePA_EU-Pilot_V1.53.1/#5). | `25^^^&1.3.6.1.4.1.19376.3.276.1.5.11&ISO` | 

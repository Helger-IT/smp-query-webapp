# smp-query-webapp

<!-- ph-badge-start -->
[![Sonatype Central](https://maven-badges.sml.io/sonatype-central/com.helger/smp-query-webapp/badge.svg)](https://maven-badges.sml.io/sonatype-central/com.helger/smp-query-webapp/)
[![javadoc](https://javadoc.io/badge2/com.helger/smp-query-webapp/javadoc.svg)](https://javadoc.io/doc/com.helger/smp-query-webapp)

> If this project saved you some time or made your day a little easier, a star would mean a lot — it helps others find it too.
<!-- ph-badge-end -->

Small web application that allows an arbitrary SMP and DNS query and returns JSON results
This is the API subset parts from https://peppol.helger.com for standalone usage.

This project is part of my Peppol solution stack. See https://github.com/phax/peppol for other components and libraries in that area.

A prebuild Docker image is available on Docker Hub as `phelger/smpqwa:latest` (for `linux/amd64` and `linux/arm64`).
The image `phelger/smpqwa-arm64:latest` (for `linux/arm64` only) is still built for backwards compatibility only - use `phelger/smpqwa` instead (up to v1.0.2, `phelger/smpqwa` was for `linux/amd64` only).
The images are built and pushed with `docker/build-all.sh [version]`.

## Supported query APIs

* SMP query all document types of a participant
    * GET `/api/smpquery/{SML-ID}/{participant-ID}[?businessCard=false&xmlSchemaValidation=true&verifySignature=true]`
* SMP query all endpoints of a participant for a certain document type
    * GET `/api/smpquery/{SML-ID}/{participant-ID}/{docType-ID}[?xmlSchemaValidation=true&verifySignature=true]`
* SMP query the Business Card of a participant
    * GET `/api/businesscard/{SML-ID}/{participant-ID}`
* Check if a participant is registered in the Peppol Network (via DNS)
    * GET `/api/ppidexistence/{SML-ID}/{participant-ID}`

See the Wiki page https://github.com/Helger-IT/smp-query-webapp/wiki/REST-API for the full API description.

Supported SML servers are `peppoltest` (Peppol T-SML), `peppolprod` (Peppol SML) and `autodetect` (automatic detection).
Additionally SML servers `nemhandeltest` (Nemhandel Test SML) and `nemhandelprod` (Nemhandel Prod SML) can be enabled via configuration property `nemhandel.support.enabled`.

## Configuration parameters

Default configuration is provided in file `src/main/resources/application.properties`.
Each property can be overridden via environment variables and Java system properties - see https://github.com/phax/ph-commons/wiki/ph-config for details.

The default configuration should pretty much work out of the box.
Supported properties are:

* **`global.debug`**: global debug settings. Should always be `false`
* **`global.production`**: global production mode. Should always be `true`. This has nothing to do with the Peppol stage.
* **`webapp.datapath`**: where to store data. Does not need to be a persistent volume.
* **`webapp.checkfileaccess`**: check file access on startup. Should always be `false`.
* **`rest.log.exceptions`**: this property enables or disables the detailed logging of exceptions that occur while processing REST calls. By default the logging is disabled.
* **`rest.exceptions.payload`**: this property enables or disables the provision of HTTP response contents in case of errors from the REST API. By default this is disabled.
* **`nemhandel.support.enabled`**: if this property is set to `true` then the SML configurations `nemhandeltest` and `nemhandelprod` are enabled.

SMP Client configuration properties as described on https://github.com/phax/peppol-commons/tree/master?tab=readme-ov-file#configuration

## Building from source

```
mvn clean install
```

Output: `target/*.war`

Build the Docker image from a released version (the WAR file is taken from the GitHub release page):

```
docker build --pull --build-arg VERSION=1.0.2 -t phelger/smpqwa .
```

## Running

Running the Docker image (deployed to Docker Hub):

```
docker run -d --name smpqwa -p 8080:8080 phelger/smpqwa
```

The image contains a Docker `HEALTHCHECK` based on `/ping`, so the container is reported as `healthy` as soon as the web application answers.

## Internal notes to myself

Deployment:

```
docker login -u phelger
docker push phelger/smpqwa
```

## News and Noteworthy

v2.0.0 - 2026-12-14
* Java 21 is now the minimum requirement
* **Security: the Docker image disables the HotSpot Base64 intrinsic (`-XX:-UseBASE64Intrinsics`) as mitigation for CVE-2026-114938 ("Java2Shell").**
* The `Dockerfile` now takes the WAR file from the GitHub release page instead of the local `target` folder, so that Docker builds are deterministic.
  The version to package is passed via `--build-arg VERSION=x.y.z` and is required; `docker/build-all.sh [version]` passes it.
* The Docker image sets `-XX:InitialRAMPercentage=10 -XX:MinRAMPercentage=50 -XX:MaxRAMPercentage=80` and no longer contains the default Tomcat web applications of `webapps.dist`
* The Docker image has a `HEALTHCHECK` based on `/ping` and carries the OCI labels (`org.opencontainers.image.*`)
* The default image `phelger/smpqwa` is now built for linux/amd64 and linux/arm64.
  `phelger/smpqwa-arm64` is still built for backwards compatibility only - use `phelger/smpqwa` instead
* Moved the build script `build-and-deploy-docker.sh` to `docker/build-all.sh`

v1.0.2 - 2026-10-22
* **Security: the Docker image now blocks the 16 compromised eMudhra intermediate CA certificates.**
  The private keys of 8 eMudhra intermediate CAs were compromised, and each of them is also cross-signed by Sectigo's AAA Certificate Services, which is still trusted by the JDK.
  The Java runtime does not check revocation by default, so outbound HTTPS connections relying on the JDK trust store could accept forged certificates.
  The `Dockerfile` now appends the SHA-256 hashes of all 16 certificates to the JDK `blocked.certs` file.
  The step is skipped if the base image already contains the entries.
  Existing deployments must pull the new image, or add the hashes to the `blocked.certs` file of their own JDK.
  See [phoss-ap #115](https://github.com/phax/phoss-ap/issues/115)

v1.0.1 - 2026-09-24
* Updated to peppol-commons v13.0.0

v1.0.0 - 2026-09-03
* Starting releases

2026-08-20
* The Docker image is now based on `tomcat:10.1-jre25` instead of `tomcat:10-jdk21`
* Enabled native access for Tomcat on JDK 25 via `--enable-native-access=ALL-UNNAMED`

2026-03-20
* All lookups can use the Peppol SML instead of the EC SML
* Replace the SML ID `digittest` with `peppoltest`
* Replace the SML ID `digitprod` with `peppolprod`

2026-01-21
* Added optional support for the Nemhandel SML configurations.
  Based on #4

2025-11-17
* Improved the error handling of the SMP query APIs based on #3 - returning 404 if not found

2025-10-20
* Replace API `/api/is-in-peppol/{smlid}/{participantID}` with `/api/ppidexistence/{smlid}/{participantID}` to be in sync with peppol.helger.com
* All the API implementations are now shared between this application and Peppol Practical 

2025-10-01
* Added new API `/api/is-in-peppol/{smlid}/{participantID}`

2025-09-17
* Updated the truststore for the latest Directory TLS certs
* Fixed a potential problem with DNS lookup results ending with '/'

2025-07-21
* Extended the truststore to contain Peppol PKI G3 CAs as well

---

My personal [Coding Styleguide](https://github.com/phax/meta/blob/master/CodingStyleguide.md) |
It is appreciated if you star the GitHub project if you like it.

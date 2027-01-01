# Oviva's hardened java-21 image (Distroless, java-launcher, runs as nonroot 65532), published under Apache 2.0.
# Pinned by digest: ghcr tags are not immutable.
FROM ghcr.io/oviva-ag/base-images/java-21:v1.10.0@sha256:3fcd14f03d451ecb1abc6bfaf25b22698333d6896cf588e4433b83ef517ec1b5

LABEL org.opencontainers.image.source=https://github.com/oviva-ag/epa4all-client

# Java dependencies
COPY target/lib /deployments/

# application
COPY target/epa4all-rest-service.jar /deployments/

WORKDIR /deployments

# The launcher runs this class with /deployments and its jars on the classpath.
ENV JAVA_MAIN_CLASS=com.oviva.telematik.epa4all.restservice.Main

# Configure the JAVA_OPTIONS, you can add -XshowSettings:vm to also display the heap size.
ENV JAVA_OPTIONS="-XX:-UseBASE64Intrinsics"

ENV EPA4ALL_LOG_LEVEL=INFO

# Already the base image's user; stated here so scanners see it.
USER nonroot

EXPOSE 8080

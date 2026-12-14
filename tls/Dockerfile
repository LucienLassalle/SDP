FROM alpine:3.25.0@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

RUN apk add --no-cache openssl \
 # uid 1000 = utilisateur node de l'application, seul à devoir lire la clé
 && adduser -D -H -u 1000 tls \
 && install -d -o tls -g tls -m 0755 /tls

COPY gen-cert.sh /usr/local/bin/gen-cert

USER tls
ENTRYPOINT ["/usr/local/bin/gen-cert"]

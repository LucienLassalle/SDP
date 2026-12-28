FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

RUN apk add --no-cache openssl \
 # uid 1000 = utilisateur node de l'application, seul à devoir lire la clé
 && adduser -D -H -u 1000 tls \
 && install -d -o tls -g tls -m 0755 /tls

COPY gen-cert.sh /usr/local/bin/gen-cert

USER tls
ENTRYPOINT ["/usr/local/bin/gen-cert"]

# Image for the vault-init service: alpine with the tools vault-init.sh needs.
# Built once by docker compose and then taken from the build cache, so a restart
# no longer downloads the packages again.
FROM alpine:3.19
RUN apk add --no-check-certificate --no-cache curl jq openssl

FROM ubuntu:22.04

RUN apt update && apt install -y bind9 dnsutils

COPY named.conf.local /etc/bind/named.conf.local

CMD ["named", "-g"]


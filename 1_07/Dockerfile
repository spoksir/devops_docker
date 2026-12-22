FROM ubuntu:24.04

RUN apt-get update && apt-get install -y curl

WORKDIR /usr/src/app

COPY script.sh /usr/src/app/

CMD ["sh", "script.sh"]
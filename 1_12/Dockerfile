FROM ubuntu:24.04

EXPOSE 5001

RUN apt-get update && apt-get install -y curl

RUN curl -L https://deb.nodesource.com/setup_16.x | bash

RUN apt-get install -y nodejs

WORKDIR /usr/src/app

COPY . /usr/src/app

RUN npm install 

RUN npm install -g serve

RUN npm run build

CMD ["serve", "-s", "build", "-l", "5001"]
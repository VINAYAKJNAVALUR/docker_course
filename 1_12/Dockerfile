FROM ubuntu
WORKDIR /srv/app/
COPY . .
RUN apt-get update && apt-get install curl xz-utils -y
RUN curl -fsSL https://nodejs.org/dist/v16.20.2/node-v16.20.2-linux-x64.tar.xz \
    | tar -xJ -C /usr/local --strip-components=1
RUN node -v && npm -v
RUN npm install
RUN npm run build
RUN npm install -g serve
EXPOSE 5001
CMD ["serve", "-s", "-l", "5001", "build"]

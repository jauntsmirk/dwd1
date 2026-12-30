# Ubuntu as the base image
FROM ubuntu:24.04

EXPOSE 5001

WORKDIR /usr/src/app

# Install curl and download the NodeSource setup script
RUN apt-get update \
    && apt-get install -y curl \
    && curl -sL https://deb.nodesource.com/setup_16.x | bash \
    && apt-get install -y nodejs

# Verify installation
RUN node -v && npm -v

# Copy all of the source code
COPY . .

# Install all packages
RUN npm install

# Build the static files
RUN npm run build

# Use npm package called serve to serve the project in port 5001
RUN npm install -g serve

CMD ["serve", "-s", "-l", "5001", "build"]

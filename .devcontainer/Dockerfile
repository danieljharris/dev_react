# Use Debian trixie as the base image
FROM debian:trixie

# Install Node.js from NodeSource so npm is available during build
RUN apt-get update \
	&& apt-get install -y curl ca-certificates gnupg \
	&& rm -rf /var/lib/apt/lists/* \
	&& curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
	&& apt-get update \
	&& apt-get install -y nodejs \
	&& rm -rf /var/lib/apt/lists/*

# # Copy library scripts to execute
# COPY scripts/*.sh /tmp/scripts/

# Set the working directory
WORKDIR /usr/src/app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install project dependencies
RUN npm install

# Copy the rest of the application code
COPY . .

# Create the non-root remote user expected by the devcontainer
RUN groupadd --gid 1000 node \
	&& useradd --uid 1000 --gid node --shell /bin/bash --create-home node \
	&& chown -R node:node /usr/src/app

# Switch to the remote user for container sessions
USER node

# Expose the port the app runs on
EXPOSE 3000

# Start the app
CMD ["npm", "start"]
FROM node:20-alpine

# 1. Create user and group
RUN addgroup app && adduser -S -G app app

# 2. Set WORKDIR (Docker creates this as root)
WORKDIR /app

# 3. Change ownership of /app to our user immediately
RUN chown app:app /app

# 4. Switch to the non-root user BEFORE copying files
USER app

# 5. Copy files (The --chown flag is the secret weapon here)
# This ensures the files are owned by 'app' the moment they enter the image
COPY --chown=app:app package*.json ./

RUN npm install

COPY --chown=app:app . .

EXPOSE 5173

CMD ["npm", "run", "dev"]
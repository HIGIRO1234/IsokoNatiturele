# 1. Build  stage
FROM node:18 AS build 

WORKDIR /app

# copy package.json  and  install dependencies
COPY package.json ./
COPY package-lock.json ./
RUN  npm install --production 


# copy source code 
COPY . .


# build the application
RUN npm run build


# 2. Production stage (serve with  nginx)
FROM nginx:alpine

# copy built files from the build stage
COPY  --from=build /app/dist /usr/share/nginx/html


# Expose port 80
EXPOSE 80

# Copy nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Start nginx server
CMD ["nginx", "-g", "daemon off;"]
CMD ["nginx", "-g", "daemon off;"]
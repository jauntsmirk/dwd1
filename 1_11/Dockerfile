# Java 8 as specified by the README file
FROM amazoncorretto:8u514-al2-generic

EXPOSE 8080

WORKDIR /usr/src/app

# Copy the files required for dependencies to be installed
# COPY mvnw* ./

# Copy all of the source code
COPY . .

# Build the project with
RUN ./mvnw package

# The command to run the application
CMD ["java", "-jar", "./target/docker-example-1.1.3.jar"]
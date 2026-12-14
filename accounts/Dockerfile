# Start with a base image containing Java runtime
FROM eclipse-temurin:25-jre

# Information around who maintains the image
LABEL "org.opencontainers.image.authors"="Jyoti Narayan Mishra <jyoti.narayan.mishra@example.com>"

# Set dedicated working directory inside the container
WORKDIR /accounts

# Add the application's jar to the image
COPY target/accounts-0.0.1-SNAPSHOT.jar accounts-0.0.1-SNAPSHOT.jar

# Document the port the microservice listens on
EXPOSE 8081

# Execute the application
ENTRYPOINT ["java", "-jar", "accounts-0.0.1-SNAPSHOT.jar"]
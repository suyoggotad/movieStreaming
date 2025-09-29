# Use official Java image
FROM openjdk:17-jdk-slim

# Set working directory inside the container
WORKDIR /app

# Copy your built JAR file
COPY build/libs/*.jar app.jar

# Expose the port your service runs on
EXPOSE 8081

# Run the JAR
ENTRYPOINT ["java", "-jar", "app.jar"]

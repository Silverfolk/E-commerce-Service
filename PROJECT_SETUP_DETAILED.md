# Detailed Project Setup Guide - Step 1.3

## Current Status: Step 1.3 - Setup Project Structure

You're at the beginning of creating your e-commerce microservices project. Let me walk you through exactly how to set up the project structure.

---

## Step 1.3.1: Create Root Directory Structure

### Create the main project folder:
```bash
# Navigate to your desired location (e.g., Desktop)
cd C:\Users\Administrator\Desktop

# Create the main project directory
mkdir E-commerce-Spring
cd E-commerce-Spring
```

### Create the complete directory structure:
```bash
# Create all the main directories
mkdir ecommerce-common
mkdir ecommerce-gateway
mkdir ecommerce-discovery
mkdir ecommerce-config
mkdir product-catalog-service
mkdir customer-service
mkdir inventory-service
mkdir order-processing-service
mkdir payment-service

# Create src directories for each service
mkdir ecommerce-common\src\main\java\com\ecommerce\common
mkdir ecommerce-common\src\main\resources
mkdir ecommerce-common\src\test\java

mkdir ecommerce-gateway\src\main\java\com\ecommerce\gateway
mkdir ecommerce-gateway\src\main\resources
mkdir ecommerce-gateway\src\test\java

mkdir ecommerce-discovery\src\main\java\com\ecommerce\discovery
mkdir ecommerce-discovery\src\main\resources
mkdir ecommerce-discovery\src\test\java

mkdir ecommerce-config\src\main\java\com\ecommerce\config
mkdir ecommerce-config\src\main\resources
mkdir ecommerce-config\src\test\java

mkdir product-catalog-service\src\main\java\com\ecommerce\product
mkdir product-catalog-service\src\main\resources
mkdir product-catalog-service\src\test\java

mkdir customer-service\src\main\java\com\ecommerce\customer
mkdir customer-service\src\main\resources
mkdir customer-service\src\test\java

mkdir inventory-service\src\main\java\com\ecommerce\inventory
mkdir inventory-service\src\main\resources
mkdir inventory-service\src\test\java

mkdir order-processing-service\src\main\java\com\ecommerce\order
mkdir order-processing-service\src\main\resources
mkdir order-processing-service\src\test\java

mkdir payment-service\src\main\java\com\ecommerce\payment
mkdir payment-service\src\main\resources
mkdir payment-service\src\test\java
```

### Your final structure should look like this:
```
E-commerce-Spring/
├── pom.xml (parent POM - we'll create this)
├── ecommerce-common/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/ecommerce/common/
│       │   └── resources/
│       └── test/java/
├── ecommerce-gateway/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/ecommerce/gateway/
│       │   └── resources/
│       └── test/java/
├── ecommerce-discovery/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/ecommerce/discovery/
│       │   └── resources/
│       └── test/java/
├── ecommerce-config/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/ecommerce/config/
│       │   └── resources/
│       └── test/java/
├── product-catalog-service/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/ecommerce/product/
│       │   └── resources/
│       └── test/java/
├── customer-service/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/ecommerce/customer/
│       │   └── resources/
│       └── test/java/
├── inventory-service/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/ecommerce/inventory/
│       │   └── resources/
│       └── test/java/
├── order-processing-service/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/ecommerce/order/
│       │   └── resources/
│       └── test/java/
└── payment-service/
    ├── pom.xml
    └── src/
        ├── main/
        │   ├── java/com/ecommerce/payment/
        │   └── resources/
        └── test/java/
```

---

## Step 1.3.2: Create Parent POM (pom.xml)

Create the parent `pom.xml` file in the root directory:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.ecommerce.platform</groupId>
    <artifactId>ecommerce-microservices</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <name>E-commerce Platform Microservices</name>
    <description>Comprehensive e-commerce platform built with Spring Boot microservices</description>

    <!-- Define all modules -->
    <modules>
        <module>ecommerce-common</module>
        <module>ecommerce-gateway</module>
        <module>ecommerce-discovery</module>
        <module>ecommerce-config</module>
        <module>product-catalog-service</module>
        <module>customer-service</module>
        <module>inventory-service</module>
        <module>order-processing-service</module>
        <module>payment-service</module>
    </modules>

    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <spring-boot.version>2.7.18</spring-boot.version>
        <spring-cloud.version>2021.0.8</spring-cloud.version>
        <docker.image.prefix>ecommerce</docker.image.prefix>
        <docker.registry>localhost:5000</docker.registry>
    </properties>

    <dependencyManagement>
        <dependencies>
            <!-- Spring Boot BOM -->
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <!-- Spring Cloud BOM -->
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>${spring-cloud.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <!-- Internal Dependencies -->
            <dependency>
                <groupId>com.ecommerce.platform</groupId>
                <artifactId>ecommerce-common</artifactId>
                <version>${project.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-maven-plugin</artifactId>
                    <version>${spring-boot.version}</version>
                </plugin>

                <plugin>
                    <groupId>com.spotify</groupId>
                    <artifactId>dockerfile-maven-plugin</artifactId>
                    <version>1.4.13</version>
                    <configuration>
                        <repository>${docker.registry}/${docker.image.prefix}/${project.artifactId}</repository>
                        <tag>${project.version}</tag>
                        <buildArgs>
                            <JAR_FILE>target/${project.build.finalName}.jar</JAR_FILE>
                        </buildArgs>
                    </configuration>
                </plugin>

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.11.0</version>
                    <configuration>
                        <source>11</source>
                        <target>11</target>
                    </configuration>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>

    <profiles>
        <profile>
            <id>docker</id>
            <build>
                <plugins>
                    <plugin>
                        <groupId>com.spotify</groupId>
                        <artifactId>dockerfile-maven-plugin</artifactId>
                    </plugin>
                </plugins>
            </build>
        </profile>
    </profiles>
</project>
```

---

## Step 1.3.3: Initialize Git Repository

```bash
# Initialize git repository
git init

# Create .gitignore file
echo "# Compiled class file
*.class

# Log file
*.log

# BlueJ files
*.ctxt

# Mobile Tools for Java (J2ME)
.mtj.tmp/

# Package Files #
*.jar
*.war
*.nar
*.ear
*.zip
*.tar.gz
*.rar

# virtual machine crash logs
hs_err_pid*
replay_pid*

# Maven
target/
pom.xml.tag
pom.xml.releaseBackup
pom.xml.versionsBackup
pom.xml.next
release.properties
dependency-reduced-pom.xml
buildNumber.properties
.mvn/timing.properties
.mvn/wrapper/maven-wrapper.jar

# IDE
.idea/
*.iws
*.iml
*.ipr
.vscode/
.settings/
.project
.classpath

# OS
.DS_Store
Thumbs.db

# Docker
.dockerignore

# Application specific
application-local.yml
application-dev.yml" > .gitignore

# Add all files to git
git add .

# Make initial commit
git commit -m "Initial project structure setup"
```

---

## Step 1.3.4: Verify Project Structure

### Check if everything is created correctly:
```bash
# List all directories
dir

# Check the structure
tree /f
```

### Test Maven build:
```bash
# Try to build the project (it will fail because modules don't have POMs yet, but that's expected)
mvn clean compile
```

---

## Step 1.3.5: Next Steps Preview

Once you complete Step 1.3, you'll move to:

**Step 2.1: Create Parent POM** ✅ (Already done above)
**Step 2.2: Implement Common Module** (Next step)

### What you'll create in Step 2.2:
1. `ecommerce-common/pom.xml`
2. Base entity classes
3. Domain events
4. Common configurations
5. Shared utilities

---

## Step 1.3.6: IDE Setup (Optional but Recommended)

### If using IntelliJ IDEA:
1. Open IntelliJ IDEA
2. Choose "Open" and select your `E-commerce-Spring` folder
3. IntelliJ will recognize it as a Maven project
4. Wait for Maven to download dependencies
5. Set Project SDK to Java 11

### If using Eclipse:
1. Open Eclipse
2. File → Import → Existing Maven Projects
3. Select your `E-commerce-Spring` folder
4. Eclipse will import all modules

---

## Troubleshooting Common Issues

### Issue 1: Maven not found
```bash
# Check if Maven is installed
mvn -version

# If not installed, download from: https://maven.apache.org/download.cgi
# Add Maven to your PATH environment variable
```

### Issue 2: Java version issues
```bash
# Check Java version
java -version

# Should show Java 11 or higher
# If not, install Java 11+ from: https://adoptium.net/
```

### Issue 3: Directory creation fails
```bash
# On Windows, if mkdir fails, try:
md ecommerce-common
md ecommerce-gateway
# etc.

# Or use Windows Explorer to create folders manually
```

---

## Verification Checklist

Before moving to Step 2.2, ensure you have:

- [ ] Created all 9 module directories
- [ ] Created src/main/java and src/test/java for each module
- [ ] Created parent pom.xml with all modules listed
- [ ] Initialized git repository
- [ ] Created .gitignore file
- [ ] Made initial git commit
- [ ] Verified directory structure
- [ ] IDE can recognize the project (optional)

---

## What's Next?

Once you complete Step 1.3, you'll be ready for **Step 2.2: Implement Common Module**. This is where you'll start creating the actual Java code and learn about:

- Domain-driven design
- Event-driven architecture
- Shared utilities and configurations
- Base entities and common patterns

Take your time with this step - getting the project structure right is crucial for the entire project!

Let me know when you've completed Step 1.3 and I'll guide you through Step 2.2! 🚀

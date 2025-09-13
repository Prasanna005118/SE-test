# SE-test
Q1. <finalName> is Food-System → What artifact is generated?
👉 Food-System.war (if packaging = war) or Food-System.jar (if packaging = jar).

Q2. Download repo and list files

Eclipse GUI: File > Import > Git > Projects from Git > Clone URI.

CLI:

git clone <repo_url>
ls -R
Q3. JUnit version left out → Add 4.13.2

Symptom: In Eclipse, your pom.xml shows red error:

'dependencies.dependency.version' for junit:junit:jar is missing.


Fix in GUI:

Open pom.xml → Dependencies tab → click Add.

Enter:

Group ID: junit

Artifact ID: junit

Version: 4.13.2

Scope: test

Save → Eclipse auto-downloads JUnit.

Check: Run mvn clean install → should build successfully.

Q4. No <version> tag at all

Symptom: Build still runs but Maven logs:

[WARNING] 'dependencies.dependency.version' missing.


Fix: Always specify versions in pom.xml.
Example fix for Spring:

<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-core</artifactId>
  <version>5.3.20</version>
</dependency>

Q5. Misspelled <artifactId>

Symptom: Eclipse shows:

Failure to find org.springframewrok:spring-core:pom:5.3.20


Fix:

Double-check spelling in pom.xml.

Correct to org.springframework.

Run Right-click project > Maven > Update Project.

CLI Debug:

mvn dependency:tree


Shows which dependency failed.

Q6. XML mistakes in pom.xml

Symptom:

Non-parseable POM … mismatched tag at line X


Fix in Eclipse:

Open pom.xml in XML tab.

Validate → red underline shows exact broken tag.

Correct mismatched <dependency> or <version> closing tags.

Tip: Use the Overview tab in Eclipse POM editor, it prevents invalid XML.

Q7. Servlet-api dependency issue

Symptom:

javax.servlet.* not found


Reason: servlet-api must be provided (Tomcat gives it at runtime).

Fix:

<dependency>
  <groupId>javax.servlet</groupId>
  <artifactId>servlet-api</artifactId>
  <version>2.5</version>
  <scope>provided</scope>
</dependency>


Save → Eclipse downloads it → error clears.

Q8. <packaging> removed

Symptom: Output JAR even if webapp project.

Fix: Restore packaging:

<packaging>war</packaging>

Q9. ClassNotFoundException after mvn clean install

Symptom at runtime:

java.lang.ClassNotFoundException: org.springframework.web.servlet.DispatcherServlet


Fix: Add missing Spring MVC dependency:

<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-webmvc</artifactId>
  <version>5.3.20</version>
</dependency>


Rebuild → redeploy WAR → test.

Q10. No plugin found for prefix tomcat

Symptom:

No plugin found for prefix 'tomcat'


Fix: Add plugin to pom.xml:

<build>
  <plugins>
    <plugin>
      <groupId>org.apache.tomcat.maven</groupId>
      <artifactId>tomcat7-maven-plugin</artifactId>
      <version>2.2</version>
    </plugin>
  </plugins>
</build>


Run again:

mvn tomcat7:run

Q11. spring-web-mvc with no version

Symptom:

'dependencies.dependency.version' is missing


Fix: Add version:

<version>5.3.20</version>

Q12. Add JUnit-4.13-beta-2

Add in Dependencies tab → version 4.13-beta-2.

Run mvn clean install → Eclipse JUnit test runner works.

Q13 & Q14 (finalName & packaging)

Q13 Fix: <finalName>myservletapp</finalName> produces myservletapp.war.

Q14 Fix: Changing <packaging> from jar → war ensures Tomcat can deploy

Q15 Part 1: Maven Parent-Child Project
What is a Parent in Maven?

A parent project is just another Maven project (with its own pom.xml) that contains common configuration for other projects.

Children (modules) inherit dependencies, plugins, and settings from the parent, so you don’t repeat code.

🔹 Step 1: Create the Parent Project

In Eclipse:

Go to File → New → Maven Project.

Select Create a simple project (skip archetype selection) and click Next.

Group Id: com.example

Artifact Id: parent-project

Packaging: pom (important! parent must be pom type).

Finish.

Now you have a new project called parent-project with a pom.xml.

🔹 Step 2: Add Modules (Children)

Suppose you cloned two Maven projects (say service-a and service-b).

Place those two projects in the same workspace folder as parent-project.

Edit parent-project/pom.xml and add:

<modules>
    <module>../service-a</module>
    <module>../service-b</module>
</modules>


👉 ../ means “go up one directory” and look for the module. Adjust paths if needed.

🔹 Step 3: Link Children to Parent

Open service-a/pom.xml and add at the top:

<parent>
    <groupId>com.example</groupId>
    <artifactId>parent-project</artifactId>
    <version>1.0-SNAPSHOT</version>
    <relativePath>../parent-project/pom.xml</relativePath>
</parent>


Do the same for service-b/pom.xml.

🔹 Step 4: Add Common Config in Parent

Example (parent-project/pom.xml):

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <version>3.1.0</version>
        </dependency>
    </dependencies>
</dependencyManagement>


👉 Now children only need:

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>


(no version needed, they inherit from parent!)

✅ At this point, your Maven multi-module project is ready. You can run Build → Run As → Maven Install on the parent, and it will build both children

What is a Dockerfile?

A Dockerfile is just a text file with instructions that tell Docker how to build an image of your application. Think of it like a recipe:

Pick a base image (e.g., Tomcat).

Copy your WAR/JAR file.

Tell Docker which port to expose.

Tell it how to start your app.

🐳 Where do I put the Dockerfile?

👉 Place it in the root of your Maven project, where your pom.xml is.

Example folder structure:

hospital-mgmt/
 ├── src/
 ├── target/
 │    └── hospital-mgmt.war
 ├── pom.xml
 └── Dockerfile   👈 create here

🐳 Writing the Dockerfile Line by Line

Open a text editor (Notepad, VS Code, or Eclipse text editor) → create a new file named Dockerfile (no extension). Paste this:

# Step 1: Use official Tomcat image as the base
FROM tomcat:9.0-jdk11

# Step 2: Remove default Tomcat ROOT webapp (optional cleanup)
RUN rm -rf /usr/local/tomcat/webapps/ROOT

# Step 3: Copy your Maven-built WAR into Tomcat’s webapps directory
COPY target/*.war /usr/local/tomcat/webapps/ROOT.war

# Step 4: Expose port 8080 so we can access the app
EXPOSE 8080

# Step 5: Command to run Tomcat when container starts
CMD ["catalina.sh", "run"]

📝 What each line means
FROM tomcat:9.0-jdk11

This downloads and uses Tomcat version 9 with JDK 11 installed.

Think of it as: "start with a computer that already has Tomcat + Java installed".

RUN rm -rf /usr/local/tomcat/webapps/ROOT

By default, Tomcat ships with a “ROOT” app (the welcome page).

We delete it so only your WAR runs as the main app.

COPY target/*.war /usr/local/tomcat/webapps/ROOT.war

After you build with Maven, your WAR file (e.g. hospital-mgmt.war) will be inside target/.

This copies it into Tomcat’s webapps folder.

We rename it to ROOT.war → so when you open http://localhost:9090, it loads your app directly.

EXPOSE 8080

This tells Docker: “my app listens on port 8080 inside the container”.

Later we’ll map it to a port on your Windows machine (like 9090).

CMD ["catalina.sh", "run"]

This is the startup command.

It runs Tomcat and keeps it alive inside the container.

🐳 Next Steps After Writing Dockerfile

Build your WAR file in Eclipse

Right click your project → Run As → Maven install.

This generates target/hospital-mgmt.war.

Open Command Prompt in your project folder

cd path\to\hospital-mgmt


Build Docker image

docker build -t hospital-mgmt .


-t hospital-mgmt gives your image a name.

. means "look for Dockerfile in this folder".

Run the container

docker run -d -p 9090:8080 --name hospital-app hospital-mgmt


-d → run in background.

-p 9090:8080 → map container port 8080 to your computer port 9090.

--name hospital-app → name the container.

Test in browser
Open:

http://localhost:9090


You should see your app running! 🎉

Part 2: Docker Compose Setup
🔹 Step 1: Dockerfile Recap

Each service needs its own Dockerfile in the root folder of the project (service-a/, service-b/).

Example service-a/Dockerfile:

# 1. Use official JDK image as base
FROM openjdk:17-jdk-slim

# 2. Set working directory inside container
WORKDIR /app

# 3. Copy jar file into container
COPY target/service-a-0.0.1-SNAPSHOT.jar app.jar

# 4. Run jar when container starts
ENTRYPOINT ["java","-jar","app.jar"]


👉 Explanation:

FROM: starts with a prebuilt Java runtime.

WORKDIR: inside-container folder.

COPY: puts your compiled jar inside.

ENTRYPOINT: command that runs when container starts.

🔹 Step 2: Build and Test Single Container

From inside service-a/:

docker build -t service-a .
docker run -p 8080:8080 service-a


Now your app runs in Docker!

🔹 Step 3: Docker Compose for Multiple Services

Create a file named docker-compose.yml in the root folder (outside both services):

version: "3.9"
services:
  service-a:
    build: ./service-a
    ports:
      - "8080:8080"
    depends_on:
      - service-b

  service-b:
    build: ./service-b
    ports:
      - "8081:8080"


👉 Explanation:

build: ./service-a → looks for a Dockerfile in service-a/.

ports: "8080:8080" → maps container port → host port.

depends_on → makes sure service-b starts before service-a.

🔹 Step 4: Run Everything

In the same folder as docker-compose.yml:

docker-compose up --build


👉 This builds and runs both services at once.

http://localhost:8080 → Service A

http://localhost:8081 → Service B

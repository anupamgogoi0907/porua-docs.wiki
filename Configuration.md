## Maven Setting
Please add the following repository to your Maven settings.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" 
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 
  http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <activeProfiles>
    <activeProfile>porua</activeProfile>
  </activeProfiles>
  <profiles>
    <profile>
      <id>porua</id>
      <repositories>
        <repository>
          <id>porua-repo</id>
          <url>https://bitbucket.org/anupamgogoi/porua-artifacts/raw/master/</url>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>porua-plugin</id>
          <url>https://bitbucket.org/anupamgogoi/porua-artifacts/raw/master/</url>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  </profiles>
</settings>
```
## Create Porua Application
Use the following archetype to create a Porua Application.
```
mvn -B archetype:generate \
    -DarchetypeGroupId=com.porua \
    -DarchetypeArtifactId=archetype-porua-archetype \
    -DarchetypeVersion=1.0.0  \
    -DgroupId=com.dev.app \
    -DartifactId=my-app
```
## Import Porua Application To Eclipse
Once the project is created now import it to eclipse. The Maven libraries might not be in the classpath. So, execute the following Maven command.
```
mvn compile
mvn eclipse:eclipse
```
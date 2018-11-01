<?xml version="1.0" encoding="UTF-8"?>

<settings xmlns="http://maven.apache.org/settings/1.0.0"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">

	<pluginGroups>
		<pluginGroup>org.sonarsource.scanner.maven</pluginGroup>
	</pluginGroups>
	

	<mirror>
		<id>Central</id>
		<url>http://repo1.maven.org/maven2</url>
		<mirrorOf>central</mirrorOf>
		<!-- United States, St. Louis -->
	</mirror>




	<servers>

		<!-- FIDO public Release Repository -->
		<!--server> <id>fido-public</id> <username>catalyst</username> <password>catalyst</password> 
			</server -->

		<server>
			<id>fido-public</id>
			<username>fido</username>
			<password>fido00</password>
		</server>

		<server>
			<id>fido-snapshots</id>
			<username>catalyst</username>
			<password>catalyst</password>
		</server>

		<server>
			<id>springframework</id>
			<username>catalyst</username>
			<password>catalyst</password>
		</server>

		<!-- server> <id>fidoserver</id> <username>tomcat</username> <password>tomcat</password> 
			</server -->
		<!-- server> <id>repository for Anyframe SDS</id> <username>anyframe</username> 
			<password>sds</password> </server -->
	</servers>

	<mirrors>

		<mirror>
			<id>mirrorOfCentral</id>
			<name>http protocol instead of https</name>
			<url>http://repo.maven.apache.org/maven2/</url>
			<mirrorOf>central</mirrorOf>
		</mirror>

	</mirrors>

	<profiles>
	    <profile>
            <id>sonar</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>

            <properties>
                <!-- Optional URL to server. Default value is http://localhost:9000 -->
                <sonar.host.url>
                  http://localhost:9000/
                </sonar.host.url>
            </properties>
        </profile>
	
		<profile>
			<id>Anyframe</id>
			<activation>
				<activeByDefault>true</activeByDefault>
				<jdk>1.6</jdk>
			</activation>

		</profile>
	</profiles>
</settings>

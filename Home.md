Welcome to the ansible-server-configuration wiki!
TO DO:
https://stackoverflow.com/questions/10117943/what-is-the-good-way-of-setting-java-home-system-wide-in-linux-etc-profile-or

<plugin>
 	<groupId>org.jacoco</groupId>
 	<artifactId>jacoco-maven-plugin</artifactId>
 	<version>0.8.1</version>
 	<configuration>
 	<destFile>${basedir}/target/jacoco.exec</destFile>
 	<dataFile>${basedir}/target/jacoco.exec</dataFile>
 	</configuration>
 	<executions>
 	<execution>
 	<id>jacoco-initialize</id>
 	<goals>
 	<goal>prepare-agent</goal>
 	</goals>
 	</execution>
 	<execution>
 	<id>jacoco-site</id>
 	<phase>package</phase>
 	<goals>
 	<goal>report</goal>
 	</goals>
 	</execution>
 	</executions>
 	</plugin>

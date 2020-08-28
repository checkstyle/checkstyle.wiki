Artifacts are at https://oss.sonatype.org/content/repositories/snapshots/com/puppycrawl/tools/checkstyle/

just update your pom.xml with

```
</project>
     ....
	<pluginRepositories>
                .... 
		<pluginRepository>
			<id>oss.sonatype.org</id>
			<name>oss.sonatype.org</name>
			<url>https://oss.sonatype.org/content/repositories/snapshots</url>
			<snapshots>
				<enabled>true</enabled>
				<updatePolicy>always</updatePolicy>
			</snapshots>
		</pluginRepository>

	</pluginRepositories>

</project>
```

usage (to get latest):
```
    <dependency>
      <groupId>com.puppycrawl.tools</groupId>
      <artifactId>checkstyle</artifactId>
      <version>8.36-SNAPSHOT</version>
    </dependency>
```
or (very very exact version for file [checkstyle-8.36-20200828.031041-135.jar](https://oss.sonatype.org/content/repositories/snapshots/com/puppycrawl/tools/checkstyle/8.36-SNAPSHOT/))
```
    <dependency>
      <groupId>com.puppycrawl.tools</groupId>
      <artifactId>checkstyle</artifactId>
      <version>8.36-20200828.031041-135</version>
    </dependency>
```

Artefacts are at https://oss.sonatype.org/content/repositories/snapshots/com/puppycrawl/tools/checkstyle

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
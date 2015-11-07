If you project depends on specific version of hadoop and you want to test you project with it, you can declare dependencyMangement in your pom.xml and put there next dependencies:
```
            <dependency>
                <groupId>org.apache.hadoop</groupId>
                <artifactId>hadoop-minicluster</artifactId>
                <version>${hadoop.version}</version>
            </dependency>
            <dependency>
                <groupId>org.apache.hadoop</groupId>
                <artifactId>hadoop-common</artifactId>
                <version>${hadoop.version}</version>
            </dependency>
```
hadoop.version - is vesion of hadoop used in you project.
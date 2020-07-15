## Add Selcukes Report Plugin to pom.xml
```xml
<build>
        <plugins>
            <plugin>
                <groupId>io.github.selcukes</groupId>
                <artifactId>selcukes-report-plugin</artifactId>
                <version>0.0.1</version>
                <executions>
                    <execution>
                        <id>report</id>
                        <phase>post-integration-test</phase>
                        <goals>
                            <goal>reporting</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <sourceJsonReportDirectory>${project.build.directory}/cucumber-reports</sourceJsonReportDirectory>
                    <generatedHtmlReportDirectory>${project.build.directory}/selcukes-html-reports
                    </generatedHtmlReportDirectory>
                    <customParameters>
                        <Title>Selcukes Test</Title>
                        <URL>http://www.google.com</URL>
                        <_KeysStartingWithAnUnderscoreAreHidden>This is a long text that is displayed without the key.
                            This can be used to display longer texts in the report!
                        </_KeysStartingWithAnUnderscoreAreHidden>
                    </customParameters>

                    <!-- Optional report page title -->
                    <customPageTitle>My Test Report</customPageTitle>

                    <expandBeforeAfterHooks>true</expandBeforeAfterHooks>

                </configuration>
            </plugin>
        </plugins>
    </build>
```
## Execute reporting goal:
```xml
mvn selcukes-report:reporting
```
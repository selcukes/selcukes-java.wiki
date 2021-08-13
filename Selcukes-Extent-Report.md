**How to integrate Selcukes Extent Report**
* Add following Maven dependencies to pom.xml
```xml
<dependency>
    <groupId>com.aventstack</groupId>
    <artifactId>extentreports</artifactId>
    <version>LATEST<version>
    <scope>provided</scope>
</dependency>

<dependency>
    <groupId>io.github.selcukes</groupId>
    <artifactId>selcukes-extent-reports</artifactId>
    <version>LATEST<version>
    <scope>provided</scope>
</dependency>
```
* Create extent.properties file in src/test/resources
```xml
extent.reporter.spark.start=true
extent.reporter.spark.out=target/extent-reports/Sample.html
systeminfo.Author=Ramesh
timestamp.report=false
thumbnail.report=false
```
* Add Selcukes Extent Report plugin to cucumber runner
```java
@CucumberOptions(tags = "@tag1", plugin = {
        "io.github.selcukes.extent.report.SelcukesExtentAdapter:",
        "html:target/cucumber-reports/cucumber.html", "json:target/cucumber-reports/cucumber.json"

})
```

* Update Cucumber Hooks file as follows 
```java
package io.github.selcukes.extent.report.steps;

import io.cucumber.java.*;
import io.github.selcukes.commons.logging.Logger;
import io.github.selcukes.commons.logging.LoggerFactory;
import io.github.selcukes.extent.report.Reporter;
import io.github.selcukes.extent.report.utils.DriverManager;
import org.openqa.selenium.WebDriver;

public class CucumberHooks {
    private final Logger logger = LoggerFactory.getLogger(getClass());

    private Reporter reporter;
    WebDriver driver;

    public CucumberHooks(DriverManager driverManager) {
        driver = driverManager.getDriver();
    }


    @Before
    public void beforeTest(Scenario scenario) {
        reporter = Reporter.getReport();
        reporter.start() //Initialise Extent Report and start recording logRecord
                .initSnapshot(driver); //Initialise Full page screenshot
        logger.info(() -> "Starting Scenario .." + scenario.getName());
        reporter.attachAndRestart(); // Attach INFO logs and restart logRecord

    }

    @BeforeStep
    public void beforeStep(Scenario scenario) {

        logger.info(() -> "Before Step");
        reporter.attachAndRestart(); // Attach INFO logs and restart logRecord
    }

    @AfterStep
    public void afterStep(Scenario scenario) {
        logger.info(() -> "After Step");
        reporter.attachScreenshot(); //Attach Full page screenshot
        reporter.attachAndRestart(); // Attach INFO logs and restart logRecord
    }

    @After
    public void afterTest(Scenario scenario) {
        logger.info(() -> "Completed Scenario .." + scenario.getName());
        reporter.attachAndClear(); // Attach INFO logs and clear logRecord
    }
}

```
The above Hooks class will take care of extent report integration <br/> <br/>
**Note:** Use Selcukes Logger to attach custom info logs to extent report <br/>

If you are not using selcukes **webdriver-binaries** dependencyin your project then add below depedecy to
```xml
<dependency>
    <groupId>io.github.selcukes</groupId>
    <artifactId>selcukes-commons</artifactId>
    <version>LATEST<version>
    <scope>provided</scope>
</dependency>
```
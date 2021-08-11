* Add Lombok dependency to pom.xml
```xml
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>LATEST</version>
            <scope>provided</scope>
        </dependency>
```
* Create lombok.config in project parent folder and add below properties
```xml
lombok.log.fieldName = logger
lombok.log.custom.declaration = io.github.selcukes.commons.logging.Logger io.github.selcukes.commons.logging.LoggerFactory.getLogger(TYPE)
```
**Usage
```java
package io.github.selcukes.extent.report.steps;

import io.cucumber.java.*;
import io.github.selcukes.extent.report.Reporter;
import io.github.selcukes.extent.report.utils.DriverManager;
import lombok.CustomLog;
import org.openqa.selenium.WebDriver;

@CustomLog
public class CucumberHooks {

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

package com.manulife.automation.selenium_core.driver.web;

import com.manulife.automation.selenium_core.common.ConfigReader;
import com.manulife.automation.selenium_core.utils.helper.ProcessManager;
import com.manulife.automation.selenium_core.utils.reports.ExtentTestNGITestListener;
import com.manulife.automation.xml_reader.ConfigXMLReader;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.function.Supplier;
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
import org.openqa.selenium.WebDriver;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.AfterTest;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.Listeners;

@Listeners({ExtentTestNGITestListener.class})
public abstract class DriverThreadManager {
	private static Logger logger = LogManager.getLogger(DriverThreadManager.class.getName());
	private static final List<WebDriver> threadPool = Collections.synchronizedList(new ArrayList());
	private String configXmlPathStr = "config/config.xml";
	private ConfigXMLReader configXmlReader;
	private static ThreadLocal<WebDriver> threadDriver = ThreadLocal.withInitial(() -> {
		try {
			return get();
		} catch (Exception var1) {
			logger.error(var1.getMessage());
			throw new RuntimeException(var1);
		}
	});

	public DriverThreadManager() {
		this.configXmlReader = new ConfigXMLReader(this.configXmlPathStr);
	}

	private static WebDriver get() throws Exception {
		WebDriver driverThread = WebDriverFactory.getDriver();
		threadPool.add(driverThread);
		return driverThread;
	}

	protected WebDriver getDriver() {
		return !ConfigReader.isNonBrowserTest() ? (WebDriver) threadDriver.get() : null;
	}

	protected void newDriver() throws Exception {
		threadDriver.set(get());
	}

	public static WebDriver getDriverStatic() {
		return (WebDriver) threadDriver.get();
	}

	@BeforeMethod(alwaysRun = true)
	public void createDriver() throws Exception {
		if (!ConfigReader.isNonBrowserTest()) {
			this.newDriver();
		}

	}

	@AfterMethod(alwaysRun = true, enabled = true, description = "Close Browser after every test and etc.")
	public void clearSettings() {
		String closeBrowserStr = this.configXmlReader.getAttributeValue("browsers.browser.value", "closeBrowser");
		if (closeBrowserStr.equalsIgnoreCase("true") && !ConfigReader.isNonBrowserTest()) {
			this.getDriver().close();
			this.getDriver().quit();
			WebDriverFactory.setReport(false);
		}

	}

	@AfterTest(alwaysRun = true, enabled = true, description = "Close Browser after the tests.")
	public void closeChromeDrivers() {
		ProcessManager.closeChromeDrivers();
	}
}
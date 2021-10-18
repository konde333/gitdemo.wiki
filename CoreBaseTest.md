package com.manulife.automation.selenium_core.base;

import com.manulife.automation.selenium_core.common.ConfigReader;
import com.manulife.automation.selenium_core.driver.web.CheckedConsumer;
import com.manulife.automation.selenium_core.driver.web.DriverBuilder;
import com.manulife.automation.selenium_core.driver.web.DriverThreadManager;
import com.manulife.automation.selenium_core.utils.DriverUtilBase;
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
import org.testng.annotations.BeforeMethod;

public class CoreBaseTest<T extends DriverUtilBase> extends DriverThreadManager {
	protected T driverUtil;
	private static final Logger logger = LogManager.getLogger(CoreBaseTest.class.getName());

	@BeforeMethod(alwaysRun = true, description = "initialize webdriver")
	public void init() {
		try {
			if (!ConfigReader.isNonBrowserTest()) {
				this.driverUtil = new DriverUtilBase(this.getDriver());
				this.driverUtil.maximizeBrowser();
				this.initializeTest();
			}
		} catch (Exception var2) {
			logger.error(var2.getMessage());
		}

	}

	public void initializeTest() throws Exception {
		DriverBuilder builder = new DriverBuilder(this.getDriver());
		builder.setConfig("en", builder::changeLanguage);
		builder.setConfig("baseUrl", builder::loadURL);
		builder.setConfig(true, builder::setReport);
	}

	public void initializeTest(String languageStr, String urlKeyStr) throws Exception {
		DriverBuilder builder = new DriverBuilder(this.getDriver());
		builder.setConfig(languageStr, builder::changeLanguage);
		builder.setConfig(urlKeyStr, builder::loadURL);
		builder.setConfig(true, builder::setReport);
	}

	public String getLanguage() throws Exception {
		String languageStr = System.getProperty("language");
		if (languageStr == null) {
			languageStr = DriverBuilder.getLanguage();
		}

		if (!languageStr.equalsIgnoreCase("english") && !languageStr.equalsIgnoreCase("french")) {
			logger.error("Please provide the correct language");
			return null;
		} else {
			return languageStr;
		}
	}
}
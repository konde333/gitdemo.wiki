package com.manulife.automation.ciam.base;

import java.io.IOException;
import java.io.InputStream;
import java.util.Properties;
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
import org.openqa.selenium.WebDriver;
import org.testng.annotations.BeforeMethod;

import com.manulife.automation.ciam.utils.DriverUtil;
import com.manulife.automation.selenium_core.base.CoreBaseTest;
import com.manulife.automation.selenium_core.common.ConfigReader;

/**
 * This class will be extended for the test case class where web browser test case will be written
 */
public class BaseTest extends CoreBaseTest<DriverUtil> {

	protected static WebDriver driver;
	static Properties properties = new Properties();
	private final static Logger log = LogManager.getLogger(BaseTest.class.getName());
	
	@BeforeMethod(alwaysRun = true, description = "initialize webdriver")
	public void init() {
		if (!ConfigReader.isNonBrowserTest()) {
			super.init();
			this.driverUtil = new DriverUtil(getDriver());
		}
	}

	public void initProperties(String language) {
		if (language.equalsIgnoreCase("french"))
			loadProperties("french.properties");
		else if (language.equalsIgnoreCase("english"))
			loadProperties("english.properties");
	}

	private static void loadProperties(String filePropertyName) {
		try (InputStream input = ClassLoader.getSystemResourceAsStream(filePropertyName)) {
			properties.load(input);
		} catch (IOException e) {
			e.printStackTrace();
			log.error(e.toString());
		}
	}

	public static String getValue(String key) {
		return properties.getProperty(key, "empty");
		//byte[] ptext = myString.getBytes(ISO_8859_1);
		//return new String(ptext, UTF_8);
	}

	protected static void loadEndpoint(String environment) {
		if (environment.equalsIgnoreCase("test"))
			loadProperties("test.properties");
		else if (environment.equalsIgnoreCase("dev"))
			loadProperties("dev.properties");
		else if (environment.equalsIgnoreCase("uat"))
			loadProperties("uat.properties");		
	}
	
	public String language() throws Exception {
		String language = getLanguage();
        return language.equalsIgnoreCase("English") ? "en" : "fr";
	}

}

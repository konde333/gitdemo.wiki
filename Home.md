package com.manulife.automation.selenium_core.utils;

import com.google.common.base.Predicate;
import com.google.common.io.Files;
import com.manulife.automation.selenium_core.utils.DriverUtilBase.1;
import com.manulife.automation.selenium_core.utils.DriverUtilBase.2;
import com.manulife.automation.selenium_core.utils.DriverUtilBase.3;
import com.manulife.automation.selenium_core.utils.DriverUtilBase.4;
import com.manulife.automation.selenium_core.utils.DriverUtilBase.5;
import com.manulife.automation.selenium_core.utils.DriverUtilBase.Column;
import com.manulife.automation.selenium_core.utils.DriverUtilBase.HeaderColumn;
import com.manulife.automation.selenium_core.utils.DriverUtilBase.HeaderRow;
import com.manulife.automation.selenium_core.utils.DriverUtilBase.Row;
import com.manulife.automation.selenium_core.utils.DriverUtilBase.TBodyColumns;
import com.manulife.automation.selenium_core.utils.DriverUtilBase.TBodyHead;
import com.manulife.automation.selenium_core.utils.DriverUtilBase.TBodyRows;
import com.manulife.automation.selenium_core.utils.exceptions.SeleniumException;
import com.manulife.automation.selenium_core.utils.helper.ClickClass;
import com.manulife.automation.xml_reader.ConfigXMLReader;
import java.awt.Color;
import java.awt.Robot;
import java.awt.image.BufferedImage;
import java.io.File;
import java.io.FileOutputStream;
import java.io.IOException;
import java.nio.file.Paths;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.Iterator;
import java.util.List;
import java.util.Set;
import java.util.concurrent.TimeUnit;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import javax.imageio.ImageIO;
import org.apache.commons.lang.StringUtils;
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
import org.openqa.selenium.Alert;
import org.openqa.selenium.By;
import org.openqa.selenium.Capabilities;
import org.openqa.selenium.Cookie;
import org.openqa.selenium.Dimension;
import org.openqa.selenium.JavascriptExecutor;
import org.openqa.selenium.NoSuchElementException;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.Platform;
import org.openqa.selenium.TakesScreenshot;
import org.openqa.selenium.TimeoutException;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.interactions.Actions;
import org.openqa.selenium.logging.LogEntries;
import org.openqa.selenium.logging.LogEntry;
import org.openqa.selenium.remote.RemoteWebDriver;
import org.openqa.selenium.support.ui.ExpectedCondition;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.Select;
import org.openqa.selenium.support.ui.WebDriverWait;
import org.testng.Assert;
import ru.yandex.qatools.ashot.AShot;
import ru.yandex.qatools.ashot.shooting.ShootingStrategies;

public class DriverUtilBase {
	protected static final Logger logger = LogManager.getLogger(DriverUtilBase.class.getName());
	protected static final int secondsToTry = getSecondsToTry();
	protected static final int implicitSearchTime = 1;
	protected static final int jQueryTimeout = 45;
	protected int clickDelay = 150;
	protected boolean clickScrolling = true;
	protected WebDriver driver;
	protected WebDriverWait wdw;
	protected Actions actions;
	Predicate<Thread> threadAlive = (timeoutThread) -> {
		return !timeoutThread.isAlive();
	};

	public DriverUtilBase() {
	}

	public DriverUtilBase(WebDriver newDriver) {
		this.driver = newDriver;
		this.actions = new Actions(this.driver);
	}

	private static int getSecondsToTry() {
		try {
			ConfigXMLReader configXmlReader = new ConfigXMLReader("config/config.xml");
			String secondsStr = configXmlReader
					.getAttributeValue("configuration.generalSettings.frameworkSettings.value", "secondsToTry");
			logger.info("DriverUtilBase.setSecondsToTry(): Set timeout to " + secondsStr + " seconds");
			int secondsToTry = Integer.parseInt(secondsStr);
			return secondsToTry;
		} catch (Exception var3) {
			SeleniumException.throwUnexpectedErrorException(var3,
					"Timeout secondsToTry was not configured correctly. Please check your config file.");
			return 0;
		}
	}

	public WebElement waitForElementToBeAppear(By locator) {
		return this.waitForElementToBeAppear(locator, secondsToTry);
	}

	public WebElement waitForElementToBeAppear(By locator, int timeout) {
		logger.debug(
				"DriverUtilBase.waitForElementToBeAppear(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage(String.format("Timed out waiting for the element with property {%s} to appear.",
					locator.toString()));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			return (WebElement) this.wdw.until(ExpectedConditions.presenceOfElementLocated(locator));
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" to appear", locator.toString());
		}

		return null;
	}

	public WebElement waitForElementToBeVisible(By locator) {
		return this.waitForElementToBeVisible(locator, secondsToTry);
	}

	public WebElement waitForElementToBeVisible(By locator, int timeout) {
		logger.debug(
				"DriverUtilBase.waitForElementToBeVisible(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage(String.format("Timed out waiting for the element with property {%s} to be visible.",
					locator.toString()));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			return (WebElement) this.wdw.until(ExpectedConditions.visibilityOfElementLocated(locator));
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be visible", locator.toString());
		}

		return null;
	}

	public Boolean waitForElementToBeInvisible(By locator) {
		return this.waitForElementToBeInvisible(locator, secondsToTry);
	}

	public Boolean waitForElementToBeInvisible(By locator, int timeout) {
		logger.debug(
				"DriverUtilBase.waitForElementToBeInvisible(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage(String.format("Timed out waiting for the element with property {%s} to be invisible.",
					locator.toString()));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			return (Boolean) this.wdw.until(ExpectedConditions.invisibilityOfElementLocated(locator));
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be invisible", locator.toString());
		}

		return false;
	}

	public WebElement waitForElementToBeClickable(By locator) {
		return this.waitForElementToBeClickable(locator, secondsToTry);
	}

	public WebElement waitForElementToBeClickable(By locator, int timeout) {
		logger.debug(
				"DriverUtilBase.waitForElementToBeClickable(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage(String.format("Timed out waiting for the element with  property {%s} to be clickable.",
					locator.toString()));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			return (WebElement) this.wdw.until(ExpectedConditions.elementToBeClickable(locator));
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be clickable", locator.toString());
		}

		return null;
	}

	public Boolean waitForElementToBeSelected(By locator) {
		return this.waitForElementToBeSelected(locator, secondsToTry);
	}

	public Boolean waitForElementToBeSelected(By locator, int timeout) {
		logger.debug(
				"DriverUtilBase.waitForElementToBeSelected(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage(String.format("Timed out waiting for the element with property {%s} to be selected.",
					locator.toString()));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			return (Boolean) this.wdw.until(ExpectedConditions.elementToBeSelected(locator));
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be selected", locator.toString());
		}

		return false;
	}

	public Boolean waitForTextToBePresentInElementValue(By locator, String text) {
		return this.waitForTextToBePresentInElementValue(locator, text, secondsToTry);
	}

	public Boolean waitForTextToBePresentInElementValue(By locator, String text, int timeout) {
		logger.debug("DriverUtilBase.waitForTextToBePresentInElementValue(locator, text, timeout): "
				+ locator.toString() + ", " + text + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage(String.format("Timed out waiting for text {%s} to be present in locator {%s}.", text,
					locator.toString()));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			return (Boolean) this.wdw.until(ExpectedConditions.textToBePresentInElementValue(locator, text));
		} catch (NoSuchElementException var5) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var6) {
			SeleniumException.throwMismatchException(locator, text, this.getElementText(locator));
		}

		return false;
	}

	public Boolean waitForTextToBePresentInElement(By locator, String text) {
		return this.waitForTextToBePresentInElement(locator, text, secondsToTry);
	}

	public Boolean waitForTextToBePresentInElement(By locator, String text, int timeout) {
		logger.debug("DriverUtilBase.waitForTextToBePresentInElement(locator, text, timeout): " + locator.toString()
				+ ", " + text + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage(String.format("Timed out waiting for text {%s} to be present in element {%s}.", text,
					locator.toString()));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			return (Boolean) this.wdw.until(ExpectedConditions.textToBePresentInElementLocated(locator, text));
		} catch (NoSuchElementException var5) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var6) {
			SeleniumException.throwTimedOutWhileWaitingException(" to contain the text: " + text, locator.toString());
		}

		return false;
	}

	public void waitForJQueryToLoad() {
		this.waitForJQueryToLoad(45);
	}

	public void waitForJQueryToLoad(int timeout) {
      logger.debug("DriverUtilBase.waitForJQueryToLoad(timeout), " + timeout);

      try {
         ExpectedCondition<Boolean> expectedCondition = new 1(this);
         this.wdw = new WebDriverWait(this.driver, (long)timeout);
         this.wdw.withMessage(String.format("Timed out waiting for page to load ...after wait for {%s} sec", timeout));
         this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
         this.wdw.until(expectedCondition);
      } catch (Exception var3) {
         SeleniumException.throwCannotCompleteActionException("Timed out waiting for JQuery to load", var3);
      }

   }

	public Boolean waitForElementHaveSpecificText(By locator, String value) {
		return this.waitForElementHaveSpecificText(locator, value, secondsToTry);
	}

	public Boolean waitForElementHaveSpecificText(By locator, String value, int timeout) {
		logger.debug("DriverUtilBase.waitForElementHaveSpecificText(locator, value, timeout): " + locator.toString()
				+ ", " + value + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage(
					String.format("Timed out waiting for locator  {%s} have text {%s}", locator.toString(), value));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			return (Boolean) this.wdw.until(ExpectedConditions.textToBe(locator, value));
		} catch (NoSuchElementException var5) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var6) {
			SeleniumException.throwMismatchException(locator, value, this.getElementText(locator));
		}

		return false;
	}

	public void selectDropdownByValue(By locator, String value) {
		logger.debug("DriverUtilBase.selectDropdownValue(locator, value): " + locator.toString() + ", " + value);

		try {
			this.waitForElementToBeAppear(locator, secondsToTry).click();
			Select select = new Select(this.driver.findElement(locator));
			select.selectByValue(value);
		} catch (Exception var4) {
			SeleniumException.throwCannotCompleteActionException(locator,
					"Unable to select dropdown by value: " + value, var4);
		}

	}

	public void selectDropdownByText(By locator, String text) {
		logger.debug("DriverUtilBase.selectDropdownByText(locator, text): " + locator.toString() + ", " + text);

		try {
			this.waitForElementToBeAppear(locator, secondsToTry).click();
			this.wdw = new WebDriverWait(this.driver, (long) secondsToTry);
			this.wdw.withMessage(
					String.format("Timed out waiting for dropdown with the locator  {%s}", locator.toString()));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			Select select = new Select(this.driver.findElement(locator));
			this.wdw.until(ExpectedConditions.visibilityOfAllElements(select.getOptions()));
			select.selectByVisibleText(text);
		} catch (Exception var4) {
			SeleniumException.throwCannotCompleteActionException(locator, "Unable to select dropdown by text: " + text,
					var4);
		}

	}

	public void selectDropdownByIndex(By locator, int index) {
		logger.debug("DriverUtilBase.selectDropdownByIndex(locator, index): " + locator.toString() + ", " + index);

		try {
			this.waitForElementToBeAppear(locator, secondsToTry).click();
			Select select = new Select(this.driver.findElement(locator));
			select.selectByIndex(index);
		} catch (ArrayIndexOutOfBoundsException var4) {
			SeleniumException.throwIndexOutOfBoundsException(locator, index, var4);
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Unexpected Error while attempting to select dropdown " + locator.toString() + " at index "
							+ index);
		}

	}

	public String getSelectedDropdownValue(By locator) {
		return this.getSelectedDropdownValue(locator, secondsToTry);
	}

	public String getSelectedDropdownValue(By locator, int timeout) {
		logger.debug(
				"DriverUtilBase.getSelectedDropdownValue(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.waitForElementToBeAppear(locator, secondsToTry);
			Select select = new Select(this.driver.findElement(locator));
			return select.getFirstSelectedOption().getText();
		} catch (Exception var4) {
			SeleniumException.throwCannotCompleteActionException(locator,
					"Unable to get the currently selected dropdown value", var4);
			return null;
		}
	}

	public List<WebElement> getAllDropdownValues(By locator) {
		return this.getAllDropdownValues(locator, secondsToTry);
	}

	public List<WebElement> getAllDropdownValues(By locator, int timeout) {
		logger.debug("DriverUtilBase.getAllDropdownValues(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.waitForElementToBeAppear(locator, timeout);
			Select select = new Select(this.driver.findElement(locator));
			return select.getOptions();
		} catch (Exception var4) {
			SeleniumException.throwCannotCompleteActionException(locator, "Unable to get list of all dropdown values",
					var4);
			return null;
		}
	}

	public List<WebElement> getSelectedDropdownValues(By locator) {
		return this.getSelectedDropdownValues(locator, secondsToTry);
	}

	public List<WebElement> getSelectedDropdownValues(By locator, int timeout) {
		logger.debug("DriverUtilBase.getAllDropdownValues(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.waitForElementToBeAppear(locator, timeout);
			Select select = new Select(this.driver.findElement(locator));
			return select.getAllSelectedOptions();
		} catch (Exception var4) {
			SeleniumException.throwCannotCompleteActionException(locator,
					"Unable to get list of all selected dropdown values", var4);
			return null;
		}
	}

	public void maximizeBrowser() {
		logger.debug("DriverUtilBase.maximizeBrowser()");

		try {
			this.driver.manage().window().maximize();
		} catch (Exception var2) {
			SeleniumException.throwCannotCompleteActionException("Unable to maximize current browser window", var2);
		}

	}

	public void goToUrl(String url) {
		logger.debug("DriverUtilBase.goToUrl(url): " + url);

		try {
			this.driver.get(url);
		} catch (Exception var3) {
			SeleniumException.throwCannotCompleteActionException("Unable to navigate to url: " + url, var3);
		}

	}

	public void goBack() {
		logger.debug("DriverUtilBase.goBack()");

		try {
			this.driver.navigate().back();
		} catch (Exception var2) {
			SeleniumException.throwCannotCompleteActionException("Unable to navigate back in browser", var2);
		}

	}

	public void refreshPage() {
		logger.debug("DriverUtilBase.refreshPage()");

		try {
			this.driver.navigate().refresh();
		} catch (Exception var2) {
			SeleniumException.throwCannotCompleteActionException("Unable to refresh page in browser", var2);
		}

	}

	public String getUrl() {
		logger.debug("DriverUtilBase.getUrl()");

		try {
			String url = this.driver.getCurrentUrl().trim();
			return url;
		} catch (Exception var2) {
			SeleniumException.throwCannotCompleteActionException("Unable to obtain the current url", var2);
			return null;
		}
	}

	public boolean waitForUrlToBe(String expectedUrl) {
		return this.waitForUrlToBe(expectedUrl, secondsToTry);
	}

	public boolean waitForUrlToBe(String expectedUrl, int timeout) {
		logger.debug("DriverUtilBase.waitForUrlToBe(expectedUrl, timeout): " + expectedUrl + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage(String.format("Timed out waiting for url to be {%s}", expectedUrl));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			return (Boolean) this.wdw.until(ExpectedConditions.urlToBe(expectedUrl));
		} catch (TimeoutException var4) {
			SeleniumException.throwCannotCompleteActionException("Timed out waiting for url to be: " + expectedUrl,
					var4);
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5, "Error while waiting for url to be: " + expectedUrl);
		}

		return false;
	}

	public boolean waitForUrlContains(String expectedStr) {
		return this.waitForUrlContains(expectedStr, secondsToTry);
	}

	public boolean waitForUrlContains(String expectedStr, int timeout) {
		logger.debug("DriverUtilBase.waitForUrlContains(expectedStr, timeout): " + expectedStr + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage(String.format("Timed out waiting for url contains {%s}", expectedStr));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			return (Boolean) this.wdw.until(ExpectedConditions.urlContains(expectedStr));
		} catch (Exception var4) {
			var4.printStackTrace();
			return false;
		}
	}

	public void scrollIntoView(By locator) {
		logger.debug("DriverUtilBase.scrollIntoView(locator): " + locator.toString());

		try {
			((JavascriptExecutor) this.driver).executeScript("arguments[0].scrollIntoView();",
					new Object[]{this.driver.findElement(locator)});
		} catch (Exception var3) {
			SeleniumException.throwCannotCompleteActionException(locator, "Unable to scroll element into view", var3);
		}

	}

	public void scrollIntoViewSmoothly(By locator) {
		logger.debug("DriverUtilBase.scrollIntoView(locator): " + locator.toString());

		try {
			((JavascriptExecutor) this.driver).executeScript(
					"arguments[0].scrollIntoView({ block: 'end',  behavior: 'smooth' });",
					new Object[]{this.driver.findElement(locator)});
		} catch (Exception var3) {
			SeleniumException.throwCannotCompleteActionException(locator, "Unable to scroll element into view", var3);
		}

	}

	public void setClickScrolling(boolean clickScrolling) {
		logger.debug("DriverUtilBase.setClickScroll(clickScrolling): " + clickScrolling);
		this.clickScrolling = clickScrolling;
	}

	public void click(By locator) {
		this.click(locator, secondsToTry);
	}

	public void clickwithWebDriver(By locator) throws Exception {
		this.driver.findElement(locator).click();
	}

	public void click(By locator, int timeout) {
		logger.debug("DriverUtilBase.click(locator, timeout): " + locator.toString() + ", " + timeout);
		this.waitForElementToBeClickable(locator, timeout);

		try {
			if (this.clickScrolling) {
				this.scrollIntoView(locator);
			}

			this.actions.click(this.driver.findElement(locator));
			this.actions.perform();
		} catch (TimeoutException var4) {
			SeleniumException.throwCannotCompleteActionException(locator, "Unable to click element", var4);
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to click element: " + locator.toString());
		}

		this.pause(this.clickDelay);
	}

	public void clickWithSmoothScrolling(By locator) {
		this.clickWithSmoothScrolling(locator, secondsToTry);
	}

	public void clickWithSmoothScrolling(By locator, int timeout) {
		logger.debug("DriverUtilBase.click(locator, timeout): " + locator.toString() + ", " + timeout);
		this.waitForElementToBeClickable(locator, timeout);

		try {
			if (this.clickScrolling) {
				this.scrollIntoViewSmoothly(locator);
			}

			this.actions.click(this.driver.findElement(locator));
			this.actions.perform();
		} catch (TimeoutException var4) {
			SeleniumException.throwCannotCompleteActionException(locator, "Unable to click element", var4);
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to click element: " + locator.toString());
		}

		this.pause(this.clickDelay);
	}

	public void clickWithoutScroll(By locator) {
		this.clickWithoutScroll(locator, secondsToTry);
	}

	public void clickWithoutScroll(By locator, int timeout) {
		logger.debug("DriverUtilBase.clickWithoutScroll(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			boolean originalScroll = this.clickScrolling;
			this.clickScrolling = false;
			this.click(locator, timeout);
			this.clickScrolling = originalScroll;
		} catch (Exception var4) {
			SeleniumException.throwUnexpectedErrorException(var4,
					"Error while trying to click without scrolling to: " + locator.toString());
		}

	}

	public void pause(int milliseconds) {
		logger.debug("DriverUtilBase.pause(milliseconds): " + milliseconds);

		try {
			Thread.sleep((long) milliseconds);
		} catch (InterruptedException var3) {
			SeleniumException
					.throwCannotCompleteActionException("Unable to pause test for: " + milliseconds + " seconds", var3);
		}

	}

	public void clear(By locator) {
		this.clear(locator, secondsToTry);
	}

	public void clear(By locator, int timeout) {
		logger.debug("DriverUtilBase.clear(locator, timeout): " + locator.toString() + ", " + timeout);
		this.waitForElementToBeClickable(locator, timeout);

		try {
			this.driver.findElement(locator).clear();
		} catch (Exception var4) {
			SeleniumException.throwCannotCompleteActionException(locator, "Unable to clear contents of element", var4);
		}

	}

	public void sendKeys(By locator, String keys) {
		this.sendKeys(locator, keys, secondsToTry);
	}

	public void sendKeys(By locator, String keys, int timeout) {
		logger.debug("DriverUtilBase.sendKeys(locator, keys, timeout): " + locator.toString() + ", " + keys + ", "
				+ timeout);
		this.clear(locator, timeout);

		try {
			this.driver.findElement(locator).sendKeys(new CharSequence[]{keys});
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException(locator, "Unable to send element the keys: " + keys,
					var5);
		}

	}

	public String getText(By locator) {
		return this.getText(locator, secondsToTry);
	}

	public String getText(By locator, int timeout) {
		logger.debug("DriverUtilBase.getText(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.waitForElementToBeVisible(locator, timeout);
			return this.driver.findElement(locator).getText().trim();
		} catch (Exception var4) {
			SeleniumException.throwCannotCompleteActionException(locator, "Unable to obtain text from element", var4);
			return null;
		}
	}

	public void waitForJQueryToComplete() {
		this.waitForJQueryToComplete(45);
	}

	public void waitForJQueryToComplete(int timeout) {
      logger.debug("DriverUtilBase.waitForJQueryToComplete(timeout): " + timeout);

      try {
         ExpectedCondition<Boolean> expectedCondition = new 2(this);
         this.wdw = new WebDriverWait(this.driver, (long)timeout);
         this.wdw.withMessage(String.format("Timed out waiting for page to load ...after wait for {%s} sec", timeout));
         this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
         this.wdw.until(expectedCondition);
      } catch (Exception var3) {
         SeleniumException.throwTimedOutWhileWaitingException("JQuery to complete", "");
      }

   }

	public void switchToDefaultContentFrame() {
		logger.debug("DriverUtilBase.switchToDefaultContentFrame()");

		try {
			this.driver.switchTo().defaultContent();
		} catch (Exception var2) {
			SeleniumException.throwCannotCompleteActionException("Unable to switch to default content frame", var2);
		}

	}

	public void switchToFrameByName(By locator) {
		logger.debug("DriverUtilBase.switchToFrameByName(locator): " + locator.toString());

		try {
			this.driver.switchTo().frame(this.driver.findElement(locator));
		} catch (Exception var3) {
			SeleniumException.throwCannotCompleteActionException(locator, "Unable to switch to the specified frame",
					var3);
		}

	}

	public void switchToIframe() {
		logger.debug("DriverUtilBase.swicthToIFrame()");
		this.verifyElementPresent(By.tagName("iframe"));

		try {
			this.driver.switchTo().frame(this.driver.findElement(By.tagName("iframe")));
		} catch (Exception var2) {
			SeleniumException.throwCannotCompleteActionException("Unable to switch iframe", var2);
		}

	}

	public void selectFrame(By frameLocator) {
		this.selectFrame(frameLocator, secondsToTry);
	}

	public void selectFrame(By frameLocator, int timeout) {
		logger.debug("DriverUtilBase.selectFrame(frameLocator, timeout): " + frameLocator.toString() + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage(String.format("Timed out waiting for the frame with property {%s} to be available.",
					frameLocator.toString()));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt(this.getWebElement(frameLocator)));
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(frameLocator, "Element does not exist");
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException(frameLocator,
					"Unable to give focus to specified frame", var5);
		}

	}

	public void selectFrameByIndex(int id) {
		this.selectFrameByIndex(id, secondsToTry);
	}

	public void selectFrameByIndex(int id, int timeout) {
		logger.debug("DriverUtilBase.selectFrameByIndex(id, timeout): " + id + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt(id));
			this.driver.switchTo().frame(id);
		} catch (ArrayIndexOutOfBoundsException var4) {
			SeleniumException.throwIndexOutOfBoundsException(id, var4);
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5, "Error while trying to select frame by id: " + id);
		}

	}

	public List<WebElement> getListOfFrames() {
		logger.debug("DriverUtilBase.getListOfFrames()");

		try {
			List<WebElement> list = this.driver.findElements(By.xpath("//iframe"));
			return list;
		} catch (Exception var2) {
			SeleniumException.throwCannotCompleteActionException("Unable to get list of frames from browser", var2);
			return null;
		}
	}

	public List<WebElement> getWebElements(By locator) {
		return this.getWebElements(locator, secondsToTry);
	}

	public List<WebElement> getWebElements(By locator, int timeout) {
		logger.debug("DriverUtilBase.getWebElements(locator): " + locator.toString());

		try {
			this.waitForElementToBeAppear(locator, timeout);
			List<WebElement> list = this.driver.findElements(locator);
			return list;
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException(locator,
					"Unable to get the list of elements from locator", var5);
		}

		return null;
	}

	public int countNumberOfElements(By locator) {
		logger.debug("DriverUtilBase.countNumberOfElements(locator): " + locator.toString());

		try {
			this.driver.manage().timeouts().implicitlyWait(1L, TimeUnit.SECONDS);
			List<WebElement> elementList = this.driver.findElements(locator);
			return elementList.size();
		} catch (NoSuchElementException var3) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var4) {
			SeleniumException.throwCannotCompleteActionException(locator,
					"Unable to count the number of child elements in locator tree", var4);
		}

		return 0;
	}

	public WebElement getWebElement(By locator) {
		return this.getWebElement(locator, secondsToTry);
	}

	public WebElement getWebElement(By locator, int timeout) {
		logger.debug("DriverUtilBase.getWebElement(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.waitForElementToBeAppear(locator, timeout);
			WebElement element = this.driver.findElement(locator);
			return element;
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException(locator,
					"Unable to get the web element at the locator", var5);
		}

		return null;
	}

	public boolean verifyElementPresent(By locator) {
		return this.verifyElementPresent(locator, secondsToTry);
	}

	public boolean verifyElementPresent(By locator, int timeout) {
		logger.debug("DriverUtilBase.verifyElementPresent(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.getWebElement(locator, timeout);
			return true;
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to verify that element is present: " + locator.toString());
		}

		return false;
	}

	public void verifyElementNotPresent(By locator) {
		this.verifyElementNotPresent(locator, secondsToTry);
	}

	public void verifyElementNotPresent(By locator, int timeout) {
      logger.debug("DriverUtilBase.verifyElementNotPresent(locator, timeout): " + locator.toString() + ", " + timeout);

      try {
         this.wdw = new WebDriverWait(this.driver, (long)timeout);
         this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
         this.wdw.until(new 3(this, locator));
      } catch (NoSuchElementException var4) {
         SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
      } catch (Exception var5) {
         SeleniumException.throwUnexpectedErrorException(var5, "Error while trying to verify that an element is not present: " + locator.toString());
      }

   }

	public void verifyElementVisible(By locator) {
		this.verifyElementVisible(locator, secondsToTry);
	}

	public void verifyElementVisible(By locator, int timeout) {
		logger.debug("DriverUtilBase.verifyElementVisible(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.visibilityOfElementLocated(locator));
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to verify that element is visible: " + locator.toString());
		}

	}

	public void verifyElementNotVisible(By locator) {
		this.verifyElementNotVisible(locator, secondsToTry);
	}

	public void verifyElementNotVisible(By locator, int timeout) {
		logger.debug(
				"DriverUtilBase.verifyElementNotVisible(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.invisibilityOfElementLocated(locator));
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to verify that element is not visible: " + locator.toString());
		}

	}

	public boolean checkElementPresent(By locator) {
		logger.debug("DriverUtilBase.checkElementPresent(locator): " + locator.toString());

		try {
			this.driver.manage().timeouts().implicitlyWait(1L, TimeUnit.SECONDS);
			int size = this.driver.findElements(locator).size();
			return size > 0;
		} catch (NoSuchElementException var3) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var4) {
			SeleniumException.throwUnexpectedErrorException(var4,
					"Error while trying to check that element is present: " + locator.toString());
		}

		return false;
	}

	public boolean checkElementVisible(By locator) {
		return this.checkElementVisible(locator, secondsToTry);
	}

	public boolean checkElementVisible(By locator, int timeout) {
		logger.debug("DriverUtilBase.checkElementVisible(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.visibilityOfElementLocated(locator));
			return true;
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to check that element is visible: " + locator.toString());
		}

		return false;
	}

	public String getAttribute(By locator, String attribute) {
		return this.getAttribute(locator, attribute, secondsToTry);
	}

	public String getAttribute(By locator, String attribute, int timeout) {
		logger.debug("DriverUtilBase.getAttribute(locator, attribute, timeout): " + locator.toString() + ", "
				+ attribute + ", " + timeout);

		try {
			return this.getWebElement(locator, timeout).getAttribute(attribute).trim();
		} catch (NoSuchElementException var5) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (Exception var6) {
			SeleniumException.throwCannotCompleteActionException(locator,
					"Unable to get the element's attribute for: " + attribute, var6);
		}

		return null;
	}

	public void clickWithExecutionTimeout(By locator) {
		this.clickWithExecutionTimeout(locator, secondsToTry);
	}

	public void clickWithExecutionTimeout(By locator, int timeout) {
		logger.debug("DriverUtilBase.clickWithoutExecutionTimeout(locator, timeout): " + locator.toString() + ", "
				+ timeout);
		this.waitForElementToBeClickable(locator, timeout);

		try {
			ClickClass clickThread = new ClickClass(this.driver, locator, this.clickDelay, this.actions);
			clickThread.start();
			this.pollAttempt(timeout, 100, this.threadAlive, clickThread);
			clickThread.interrupt();
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (TimeoutException var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be cliked (with timeout)", locator.toString());
		} catch (Exception var6) {
			SeleniumException.throwUnexpectedErrorException(var6,
					"Error while trying to verify that element is visible: " + locator.toString());
		}

	}

	private void pollAttempt(int timeout, int poll, Predicate<Thread> threadTest, Thread timeoutThread) {
		logger.debug("DriverUtilBase.pollAttempt(timeout, poll, threadTest, timeoutThread): " + timeout + ", " + poll
				+ ", " + threadTest.toString() + ", " + timeoutThread.toString());
		long startTime = System.currentTimeMillis();

		while (!threadTest.test(timeoutThread)) {
			if (threadTest.test(timeoutThread) && System.currentTimeMillis() - startTime > (long) (timeout * 1000)) {
				Assert.assertTrue(false);
			}

			try {
				this.pause(poll);
			} catch (Exception var8) {
				SeleniumException.throwUnexpectedErrorException(var8, "Error while trying to poll a Predicate");
			}
		}

	}

	public File getFile(String filePath) {
		logger.debug("DriverUtilBase.getFile(filePath): " + filePath);

		try {
			File newFile = new File(filePath);
			return newFile;
		} catch (Exception var3) {
			SeleniumException.throwCannotCompleteActionException("Unable to obtain file with the path: " + filePath,
					var3);
			return null;
		}
	}

	public void deleteFile(File requiredFile) {
		logger.debug("DriverUtilBase.deleteFile(requiredFile): " + requiredFile);

		try {
			requiredFile.delete();
		} catch (Exception var3) {
			SeleniumException.throwCannotCompleteActionException("Unable to delete file with the path: " + requiredFile,
					var3);
			throw var3;
		}
	}

	public boolean fileExists(File requiredFile) {
		logger.debug("DriverUtilBase.fileExists(requiredFile): " + requiredFile);

		try {
			return requiredFile.exists();
		} catch (Exception var3) {
			SeleniumException.throwUnexpectedErrorException(var3,
					"Error while trying to find if file exists: " + requiredFile);
			return false;
		}
	}

	public int countNumberOfTabs() {
		logger.debug("DriverUtilBase.countNumberOfTabs()");

		try {
			int count = this.driver.getWindowHandles().size();
			return count;
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2,
					"Error trying to count the number of tabs currently open");
			return 0;
		}
	}

	public void takeScreenshot() {
		logger.debug("DriverUtilBase.takeScreenshot()");

		try {
			((TakesScreenshot) this.driver).getScreenshotAs(OutputType.FILE);
		} catch (Exception var2) {
			SeleniumException.throwCannotCompleteActionException("Unable to take a screenshot", var2);
		}

	}

	public String takeScreenshotAndMoveToAbsolutePath() {
		logger.debug("DriverUtilBase.takeScreenshotAndMovetoAbsolutePath()");

		try {
			File screenshot = (File) ((TakesScreenshot) this.driver).getScreenshotAs(OutputType.FILE);
			DateTimeFormatter dtf = DateTimeFormatter.ofPattern("yyyyMMdd_HHmmss");
			LocalDateTime now = LocalDateTime.now();
			File screenshotFolder = new File(
					Paths.get(".").toAbsolutePath().normalize().toString() + "/test-output/screenshots");
			screenshotFolder.mkdir();
			String moveScreenshotToPathName = Paths.get(".").toAbsolutePath().normalize().toString()
					+ "/test-output/screenshots/Screenshot" + dtf.format(now) + ".jpg";
			File moveScreenshotTo = new File(moveScreenshotToPathName);
			Files.move(screenshot, moveScreenshotTo);
			return moveScreenshotToPathName;
		} catch (Exception var7) {
			SeleniumException.throwCannotCompleteActionException(
					"Cannot complete taking a screensot and moving screenshot to test-output/screenshots", var7);
			return null;
		}
	}

	public String getBrowser() {
		logger.debug("DriverUtilBase.getBrowser()");

		try {
			Capabilities actualCapabilities = ((RemoteWebDriver) this.driver).getCapabilities();
			return actualCapabilities.getBrowserName();
		} catch (Exception var2) {
			SeleniumException.throwCannotCompleteActionException("Unable to get browser where test case is running",
					var2);
			return null;
		}
	}

	public void pressEnterUsingRobot() {
		logger.debug("DriverUtilBase.pressEnterUsingRobot()");

		try {
			Robot robot = new Robot();
			robot.keyPress(10);
			robot.keyRelease(10);
		} catch (Exception var2) {
			SeleniumException.throwCannotCompleteActionException(
					"Unable to press the enter key using Robot in active window", var2);
		}

	}

	public void pressAltKeyUsingRobot(String key) {
		logger.debug("DriverUtilBase.pressAltKeyUsingRobot(key): " + key);

		try {
			Robot robot = new Robot();
			robot.keyPress(18);
			String var3 = key.toLowerCase();
			byte var4 = -1;
			switch (var3.hashCode()) {
				case 100 :
					if (var3.equals("d")) {
						var4 = 2;
					}
					break;
				case 102 :
					if (var3.equals("f")) {
						var4 = 1;
					}
					break;
				case 115 :
					if (var3.equals("s")) {
						var4 = 0;
					}
			}

			switch (var4) {
				case 0 :
					robot.keyPress(83);
					robot.keyRelease(83);
					break;
				case 1 :
					robot.keyPress(70);
					robot.keyRelease(70);
					break;
				case 2 :
					robot.keyPress(68);
					robot.keyRelease(68);
			}

			robot.keyRelease(18);
			this.pause(1000);
		} catch (TimeoutException var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" pressed with alt key using robot", key);
		} catch (Exception var6) {
			SeleniumException.throwCannotCompleteActionException("Unable to press alt key with: " + key + " in browser",
					var6);
		}

	}

	public boolean waitForElementToBeLoaded(By locator) {
		logger.debug("DriverUtilBase.waitForElementToBeLoaded(locator): " + locator.toString());

		try {
			int counter = 0;

			while (this.countNumberOfElements(locator) == 0) {
				this.pause(100);
				++counter;
				if (counter >= 100) {
					break;
				}
			}

			if (this.countNumberOfElements(locator) != 0) {
				return true;
			}
		} catch (TimeoutException var3) {
			SeleniumException.throwTimedOutWhileWaitingException(" element to be loaded", locator.toString());
		} catch (Exception var4) {
			SeleniumException.throwUnexpectedErrorException(var4,
					"Error while waiting for element to be loaded: " + locator.toString());
		}

		return false;
	}

	public boolean isChrome() {
		logger.debug("DriverUtilBase.isChrome()");

		try {
			Capabilities actualCapabilities = ((RemoteWebDriver) this.driver).getCapabilities();
			return "chrome".equalsIgnoreCase(actualCapabilities.getBrowserName());
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2,
					"Error while trying to determine if the browser running is chrome");
			return false;
		}
	}

	public boolean isIE() {
		logger.debug("DriverUtilBase.isIE()");

		try {
			Capabilities actualCapabilities = ((RemoteWebDriver) this.driver).getCapabilities();
			return "internet explorer".equalsIgnoreCase(actualCapabilities.getBrowserName());
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2,
					"Error while trying to determine if the browser running is internet explorer");
			return false;
		}
	}

	public boolean isEdge() {
		logger.debug("DriverUtilBase.isEdge()");

		try {
			Capabilities actualCapabilities = ((RemoteWebDriver) this.driver).getCapabilities();
			return "MicrosoftEdge".equalsIgnoreCase(actualCapabilities.getBrowserName());
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2,
					"Error while trying to determine if the browser running is Edege");
			return false;
		}
	}

	public boolean isFirefox() {
		logger.debug("DriverUtilBase.isFirefox()");

		try {
			Capabilities actualCapabilities = ((RemoteWebDriver) this.driver).getCapabilities();
			return "firefox".equalsIgnoreCase(actualCapabilities.getBrowserName());
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2,
					"Error while trying to determine if the browser running is firefox");
			return false;
		}
	}

	public boolean isSafari() {
		logger.debug("DriverUtilBase.isSafari()");

		try {
			Capabilities actualCapabilities = ((RemoteWebDriver) this.driver).getCapabilities();
			return "safari".equalsIgnoreCase(actualCapabilities.getBrowserName());
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2,
					"Error while trying to determine if the browser running is safari");
			return false;
		}
	}

	public void waitForAlert() {
		this.waitForAlert(secondsToTry);
	}

	public void waitForAlert(int timeout) {
		logger.debug("DriverUtilBase.waitForAlert(timeout): " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage("Timed out waiting for Alert to be present");
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.alertIsPresent());
		} catch (TimeoutException var3) {
			SeleniumException.throwTimedOutWhileWaitingException("alert to be present", "");
		} catch (Exception var4) {
			SeleniumException.throwUnexpectedErrorException(var4, "Error while waiting for alert to be present");
		}

	}

	public boolean verifyAlertText(String expectedText) {
		return this.verifyAlertText(expectedText, secondsToTry);
	}

	public boolean verifyAlertText(String expectedText, int timeout) {
		logger.debug("DriverUtilBase.verifyAlertText(expectedText, timeout): " + expectedText + ", " + timeout);
		if (expectedText == null) {
			return false;
		} else {
			try {
				this.waitForAlert(timeout);
				Alert alert = this.driver.switchTo().alert();
				if (expectedText.equals(alert.getText())) {
					return true;
				}
			} catch (TimeoutException var4) {
				SeleniumException.throwTimedOutWhileWaitingException("verifying alert text should be: " + expectedText,
						"");
			} catch (Exception var5) {
				SeleniumException.throwUnexpectedErrorException(var5,
						"Error while verifying alert contains the text: " + expectedText);
			}

			return false;
		}
	}

	public void alertAccept() {
		this.alertAccept(secondsToTry);
	}

	public void alertAccept(int timeout) {
		logger.debug("DriverUtilBase.alertAccept(timeout): " + timeout);

		try {
			this.waitForAlert(timeout);
			Alert alert = this.driver.switchTo().alert();
			alert.accept();
		} catch (TimeoutException var3) {
			SeleniumException.throwTimedOutWhileWaitingException("test to accept alert", "");
		} catch (Exception var4) {
			SeleniumException.throwCannotCompleteActionException("Unable to accept alert", var4);
		}

	}

	public void alertDismiss() {
		this.alertDismiss(secondsToTry);
	}

	public void alertDismiss(int timeout) {
		logger.debug("DriverUtilBase.alertDismiss(timeout): " + timeout);

		try {
			this.waitForAlert(timeout);
			Alert alert = this.driver.switchTo().alert();
			alert.dismiss();
		} catch (TimeoutException var3) {
			SeleniumException.throwTimedOutWhileWaitingException("test to dismiss alert", "");
		} catch (Exception var4) {
			SeleniumException.throwCannotCompleteActionException("Unable to dismiss alert", var4);
		}

	}

	public String getAlertText() {
		return this.getAlertText(secondsToTry);
	}

	public String getAlertText(int timeout) {
		logger.debug("DriverUtilBase.getAlertText(timeout): " + timeout);

		try {
			this.waitForAlert(timeout);
			Alert alert = this.driver.switchTo().alert();
			return alert.getText();
		} catch (TimeoutException var3) {
			SeleniumException.throwTimedOutWhileWaitingException("test to get alert text", "");
		} catch (Exception var4) {
			SeleniumException.throwCannotCompleteActionException("Unable to get text from alert", var4);
		}

		return null;
	}

	public boolean isCheckboxSelected(By locator) {
		return this.isCheckboxSelected(locator, secondsToTry);
	}

	public boolean isCheckboxSelected(By locator, int timeout) {
		logger.debug("DriverUtilBase.isCheckboxSelected(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.waitForElementToBeAppear(locator, timeout);
			return this.driver.findElement(locator).isSelected();
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(
					"test to check if checkbox " + locator.toString() + " is selected", "");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while checking if checkbox " + locator.toString() + " is selected");
		}

		return false;
	}

	public void selectCheckbox(By locator) {
		this.selectCheckbox(locator, secondsToTry);
	}

	public void selectCheckbox(By locator, int timeout) {
		logger.debug("DriverUtilBase.selectCheckbox(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.waitForElementToBeAppear(locator, timeout);
			this.scrollIntoView(locator);
			if (!this.isCheckboxSelected(locator, timeout)) {
				this.driver.findElement(locator).click();
			}
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be selected", locator.toString());
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException("Unable to select checkbox: " + locator.toString(),
					var5);
		}

	}

	public void deselectCheckbox(By locator) {
		this.deselectCheckbox(locator, secondsToTry);
	}

	public void deselectCheckbox(By locator, int timeout) {
		logger.debug("DriverUtilBase.deselectCheckbox(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.waitForElementToBeAppear(locator, timeout);
			this.scrollIntoView(locator);
			if (this.isCheckboxSelected(locator, timeout)) {
				this.driver.findElement(locator).click();
			}
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be deselected", locator.toString());
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException("Unable to deselect checkbox: " + locator.toString(),
					var5);
		}

	}

	public boolean verifyCheckboxChecked(By locator) {
		return this.verifyCheckboxChecked(locator, secondsToTry);
	}

	public boolean verifyCheckboxChecked(By locator, int timeout) {
		logger.debug("DriverUtilBase.verifyCheckboxChecked(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage("Timed out waiting for checkbox to be checked");
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			return (Boolean) this.wdw.until(ExpectedConditions.attributeToBe(locator, "checked", String.valueOf(true)));
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(
					"test to verify that checkbox " + locator.toString() + " is checked", "");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to verify that checkbox is checked: " + locator.toString());
		}

		return false;
	}

	public void selectMultipleCheckboxes(List<String> locatorList) {
		this.selectMultipleCheckboxes(locatorList, secondsToTry);
	}

	public void selectMultipleCheckboxes(List<String> locatorList, int timeout) {
		logger.debug("DriverUtilBase.selectMultipleCheckboxes(locatorList, timeout): " + locatorList.toString() + ", "
				+ timeout);

		for (int x = 0; x < locatorList.size(); ++x) {
			try {
				this.selectCheckbox(By.xpath((String) locatorList.get(x)));
			} catch (TimeoutException var5) {
				SeleniumException.throwTimedOutWhileWaitingException(" to be selected",
						((String) locatorList.get(x)).toString());
			} catch (Exception var6) {
				SeleniumException.throwCannotCompleteActionException(
						"Unable to select checkbox: " + ((String) locatorList.get(x)).toString(), var6);
			}
		}

	}

	public void selectCheckboxByValue(String value) {
		this.selectCheckboxByValue(value, secondsToTry);
	}

	public void selectCheckboxByValue(String value, int timeout) {
		logger.debug("DriverUtilBase.selectCheckboxByValue(value, timeout): " + value + ", " + timeout);

		try {
			this.selectCheckbox(By.xpath("//input[@value='" + value + "'][@type='checkbox']"), timeout);
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException("to be selected", "checkbox with value: " + value);
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException("Unable to select checkbox with value: " + value,
					var5);
		}

	}

	public JavascriptExecutor getJavascriptExecutor() {
		logger.debug("DriverUtilBase.getJavascriptExecutor()");

		try {
			JavascriptExecutor jsExecutor = (JavascriptExecutor) this.driver;
			return jsExecutor;
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2,
					"Error while trying to get an instance of the javascript executor object");
			return null;
		}
	}

	public void javascriptClick(By locator) {
		logger.debug("DriverUtilBase.javascriptClick(locator): " + locator.toString());

		try {
			WebElement element = this.getWebElement(locator);
			JavascriptExecutor executor = this.getJavascriptExecutor();
			executor.executeScript("arguments[0].click();", new Object[]{element});
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be clicked using javascript", locator.toString());
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException(
					"Unable to click element using javascript: " + locator.toString(), var5);
		}

	}

	public void javascriptScrollToBottomOfPage() {
		logger.debug("DriverUtilBase.javascriptScrollToBottomOfPage()");

		try {
			JavascriptExecutor executor = this.getJavascriptExecutor();
			executor.executeScript("window.scrollTo(0, document.body.scrollHeight)", new Object[0]);
		} catch (TimeoutException var2) {
			SeleniumException.throwTimedOutWhileWaitingException("test to scroll to the bottom of the page", "");
		} catch (Exception var3) {
			SeleniumException.throwCannotCompleteActionException(
					"Unable to scroll to the bottom of the page (using javascript)", var3);
		}

	}

	public void javascriptScrollToTopOfPage() {
		logger.debug("DriverUtilBase.javascriptScrollToTopOfPage()");

		try {
			JavascriptExecutor executor = this.getJavascriptExecutor();
			executor.executeScript("window.scrollTo(0, 0)", new Object[0]);
		} catch (TimeoutException var2) {
			SeleniumException.throwTimedOutWhileWaitingException("test to scroll to the top of the page", "");
		} catch (Exception var3) {
			SeleniumException.throwCannotCompleteActionException(
					"Unable to scroll to the top of the page (using javascript)", var3);
		}

	}

	public void javascriptScrollToPointOnPage(int xCordinate, int yCordinate) {
		logger.debug("DriverUtilBase.javascriptScrollToPointOnPage(xCordinate, yCordinate): " + xCordinate + ", "
				+ yCordinate);

		try {
			JavascriptExecutor executor = this.getJavascriptExecutor();
			executor.executeScript(
					"window.scrollTo(" + Integer.toString(xCordinate) + ", " + Integer.toString(yCordinate) + ")",
					new Object[0]);
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(
					"test to scroll to point on the page with coordinates: xCoordinate = " + xCordinate
							+ " yCoordinate = " + yCordinate,
					"");
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException(
					"Unable to scroll to the coordinates: xCoordinate = " + xCordinate + " yCoordinate = " + yCordinate,
					var5);
		}

	}

	public void javascriptHighlightElement(By locator) {
		logger.debug("DriverUtilBase.javascriptHighlightElement(locator): " + locator.toString());

		try {
			WebElement element = this.getWebElement(locator);
			JavascriptExecutor executor = this.getJavascriptExecutor();
			executor.executeScript("arguments[0].style.border='3px solid red';", new Object[]{element});
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "No such element found");
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException(
					"Unable to highlight element with javascript: " + locator.toString(), var5);
		}

	}

	public void javascriptRemoveHighlightElement(By locator) {
		logger.debug("DriverUtilBase.javascriptRemoveHighlightElement(locator): " + locator.toString());

		try {
			WebElement element = this.getWebElement(locator);
			JavascriptExecutor executor = this.getJavascriptExecutor();
			executor.executeScript("arguments[0].style.border='0px';", new Object[]{element});
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "No such element found");
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException(
					"Unable to remove highlight on element with javascript: " + locator.toString(), var5);
		}

	}

	public void javascriptEnableElement(By locator) {
		logger.debug("DriverUtilBase.javascriptEnableElement(locator): " + locator.toString());

		try {
			WebElement element = this.getWebElement(locator);
			JavascriptExecutor executor = this.getJavascriptExecutor();
			executor.executeScript("arguments[0].removeAttribute('disabled');", new Object[]{element});
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "No such element found");
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException(
					"Unable to enable element with javascript: " + locator.toString(), var5);
		}

	}

	public void javascriptDisableElement(By locator) {
		logger.debug("DriverUtilBase.javascriptDisableElement(locator): " + locator.toString());

		try {
			WebElement element = this.getWebElement(locator);
			JavascriptExecutor executor = this.getJavascriptExecutor();
			executor.executeScript("arguments[0].setAttribute('disabled','true');", new Object[]{element});
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "No such element found");
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException(
					"Unable to disable element with javascript: " + locator.toString(), var5);
		}

	}

	public String javascriptGetHiddenText(By locator) {
		logger.debug("DriverUtilBase.javascriptGetHiddenText(locator): " + locator.toString());

		try {
			WebElement element = this.getWebElement(locator);
			JavascriptExecutor executor = this.getJavascriptExecutor();
			return (String) executor.executeScript("return arguments[0].innerText", new Object[]{element});
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "No such element found");
		} catch (Exception var5) {
			SeleniumException.throwCannotCompleteActionException(
					"Unable to get hidden text from element with javascript: " + locator.toString(), var5);
		}

		return null;
	}

	public boolean waitForElementToBeStale(WebElement element) {
		return this.waitForElementToBeStale(element, secondsToTry);
	}

	public boolean waitForElementToBeStale(WebElement element, int timeout) {
		logger.debug(
				"DriverUtilBase.waitForElementToBeStale(element, timeout): " + element.toString() + ", " + timeout);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeout);
			this.wdw.withMessage(String.format("Timed out waiting for the element with property {%s} to be stale.",
					element.toString()));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			return (Boolean) this.wdw.until(ExpectedConditions.stalenessOf(element));
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(element, "No such element found");
		} catch (TimeoutException var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be stale", element.toString());
		} catch (Exception var6) {
			SeleniumException.throwUnexpectedErrorException(var6,
					"Error while waiting for element to be stale: " + element.toString());
		}

		return false;
	}

	public String getElementText(By locator) {
		return this.getElementText(locator, secondsToTry);
	}

	public String getElementText(By locator, int timeout) {
		logger.debug("DriverUtilBase.getElementText(locator, timeout): " + locator.toString() + ", " + timeout);

		try {
			this.waitForElementToBeAppear(locator, timeout);
			this.waitForElementToBeVisible(locator, timeout);
			return this.getWebElement(locator).getText();
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" to get text", locator.toString());
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to retrieve text from element: " + locator.toString());
		}

		return null;
	}

	public List<WebElement> getElements(By locator) {
		logger.debug("DriverUtilBase.getElements(locator): " + locator.toString());

		try {
			List<WebElement> elements = this.driver.findElements(locator);
			return elements;
		} catch (NoSuchElementException var3) {
			SeleniumException.throwNoSuchElementException(locator, "List of elements at locator does not exist");
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" to get list of elements at that locator",
					locator.toString());
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to obtain the list of elements at: " + locator.toString());
		}

		return null;
	}

	public List<String> getListOfElementsText(By locator) {
		logger.debug("DriverUtilBase.getListOfElements(locator): " + locator.toString());

		try {
			List<WebElement> elements = this.driver.findElements(locator);
			Iterator<WebElement> elementsTextIterator = elements.iterator();
			ArrayList elementsText = new ArrayList();

			while (elementsTextIterator.hasNext()) {
				elementsText.add(((WebElement) elementsTextIterator.next()).getText());
			}

			return elementsText;
		} catch (NoSuchElementException var5) {
			SeleniumException.throwNoSuchElementException(locator, "List of elements at locator does not exist");
		} catch (TimeoutException var6) {
			SeleniumException.throwTimedOutWhileWaitingException(" to get list of element's text at that locator",
					locator.toString());
		} catch (Exception var7) {
			SeleniumException.throwUnexpectedErrorException(var7,
					"Error while trying to obtain the list of element's text at: " + locator.toString());
		}

		return null;
	}

	public void highlightElement(By locator) {
		logger.debug("DriverUtilBase.highlightElement(locator): " + locator.toString());

		try {
			JavascriptExecutor js = (JavascriptExecutor) this.driver;
			js.executeScript("arguments[0].setAttribute('style', 'background: yellow;');",
					new Object[]{this.getWebElement(locator)});
		} catch (NoSuchElementException var3) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" to highlight element", locator.toString());
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to highlight element: " + locator.toString());
		}

	}

	public void unhighlightElement(By locator) {
		logger.debug("DriverUtilBase.unhighlightElement(locator): " + locator.toString());

		try {
			JavascriptExecutor js = (JavascriptExecutor) this.driver;
			js.executeScript("arguments[0].setAttribute('style', 'background: inital;');",
					new Object[]{this.getWebElement(locator)});
		} catch (NoSuchElementException var3) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" to unhighlight element", locator.toString());
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to unhighlight element: " + locator.toString());
		}

	}

	public void hoverWebElement(By locator) {
		logger.debug("DriverUtilBase.hoverWebElement(locator): " + locator.toString());

		try {
			WebElement element = this.getWebElement(locator);
			Actions action = new Actions(this.driver);
			action.moveToElement(element).build().perform();
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (TimeoutException var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" to hover element", locator.toString());
		} catch (Exception var6) {
			SeleniumException.throwUnexpectedErrorException(var6,
					"Error while trying to hover element: " + locator.toString());
		}

	}

	public void doubleClickWebElement(By locator) {
		logger.debug("DriverUtilBase.doubleClickWebElement(locator): " + locator.toString());

		try {
			WebElement element = this.getWebElement(locator);
			Actions action = new Actions(this.driver);
			action.doubleClick(element).perform();
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (TimeoutException var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" to double click element", locator.toString());
		} catch (Exception var6) {
			SeleniumException.throwUnexpectedErrorException(var6,
					"Error while trying to double click element: " + locator.toString());
		}

	}

	public void clickMultipleWebElements(List<By> locators) {
		logger.debug("DriverUtilBase.clickMultipleWebElements(locators): " + locators.toString());

		for (int x = 0; x < locators.size(); ++x) {
			try {
				WebElement element = this.getWebElement((By) locators.get(x));
				Actions action = new Actions(this.driver);
				action.click(element).perform();
			} catch (NoSuchElementException var5) {
				SeleniumException.throwNoSuchElementException((By) locators.get(x), "Element does not exist");
			} catch (TimeoutException var6) {
				SeleniumException.throwTimedOutWhileWaitingException(" to unhighlight element",
						((By) locators.get(x)).toString());
			} catch (Exception var7) {
				SeleniumException.throwUnexpectedErrorException(var7,
						"Error while trying to unhighlight element: " + ((By) locators.get(x)).toString());
			}
		}

	}

	public void focusOnWebElement(By locator) {
		logger.debug("DriverUtilBase.focusOnWebElement(locator): " + locator.toString());

		try {
			WebElement element = this.getWebElement(locator);
			Actions action = new Actions(this.driver);
			action.moveToElement(element).perform();
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (TimeoutException var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" to focus on element", locator.toString());
		} catch (Exception var6) {
			SeleniumException.throwUnexpectedErrorException(var6,
					"Error while trying to focus on element: " + locator.toString());
		}

	}

	public void clickWebElementAtCoordinates(By locator, int xOffset, int yOffset) {
		logger.debug("DriverUtilBase.clickWebElementAtCoordinates(locator, xOffset, yOffset): " + locator.toString(),
				", " + xOffset + ", " + yOffset);

		try {
			WebElement element = this.getWebElement(locator);
			Actions action = new Actions(this.driver);
			action.moveToElement(element, xOffset, yOffset).click().perform();
		} catch (NoSuchElementException var6) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (TimeoutException var7) {
			SeleniumException.throwTimedOutWhileWaitingException(
					" to click element at coordinates: xCoordinate = " + xOffset + " yCoordinate = " + yOffset,
					locator.toString());
		} catch (Exception var8) {
			SeleniumException.throwUnexpectedErrorException(var8,
					"Error while trying to unhighlight element: " + locator.toString());
		}

	}

	public boolean verifyText(By locator, String textStr) {
		return this.verifyText(locator, textStr, secondsToTry);
	}

	public boolean verifyText(By locator, String textStr, int timeoutInt) {
		logger.debug("DriverUtilBase.verifyText(locator, textStr, timeoutInt): " + locator.toString() + ", " + textStr
				+ ", " + timeoutInt);

		try {
			this.waitForElementToBeAppear(locator, timeoutInt);
			return this.getWebElement(locator).getText().trim().equalsIgnoreCase(textStr);
		} catch (TimeoutException var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" to have text: " + textStr, locator.toString());
		} catch (Exception var6) {
			SeleniumException.throwMismatchException(locator, textStr, this.getWebElement(locator).getText().trim());
		}

		return false;
	}

	public boolean verifyTextContains(By locator, String textStr) {
		return this.verifyTextContains(locator, textStr, secondsToTry);
	}

	public boolean verifyTextContains(By locator, String textStr, int timeoutInt) {
		logger.debug("DriverUtilBase.verifyTextContains(locator, textStr, timeoutInt): " + locator.toString() + ", "
				+ textStr + ", " + timeoutInt);

		try {
			this.waitForElementToBeAppear(locator, timeoutInt);
			String elementText = this.getWebElement(locator).getText();
			return elementText.contains(textStr);
		} catch (NoSuchElementException var5) {
			SeleniumException.throwNoSuchElementException(locator, "Element does not exist");
		} catch (TimeoutException var6) {
			SeleniumException.throwTimedOutWhileWaitingException(" to have text containing: " + textStr,
					locator.toString());
		} catch (Exception var7) {
			SeleniumException.throwUnexpectedErrorException(var7,
					"Error while trying to verify text " + textStr + " in element: " + locator.toString());
		}

		return false;
	}

	public boolean verifyTitle(String titleStr) {
		return this.verifyTitle(titleStr, secondsToTry);
	}

	public boolean verifyTitle(String titleStr, int timeoutInt) {
		logger.debug("DriverUtilBase.verifyTitle(titleStr, timeoutInt): " + titleStr + ", " + timeoutInt);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeoutInt);
			this.wdw.withMessage(String.format("Timed out waiting for title to equal {%s}", titleStr));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.titleIs(titleStr));
			return true;
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException("tile of page to be: " + titleStr, "");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to verify title of page is: " + titleStr);
		}

		return false;
	}

	public boolean verifyTitleContains(String titleTextStr) {
		return this.verifyTitleContains(titleTextStr, secondsToTry);
	}

	public boolean verifyTitleContains(String titleTextStr, int timeoutInt) {
		logger.debug("DriverUtilBase.verifyTitle(titleTextStr, timeoutInt): " + titleTextStr + ", " + timeoutInt);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeoutInt);
			this.wdw.withMessage(String.format("Timed out waiting for title contains {%s}", titleTextStr));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.titleContains(titleTextStr));
			return true;
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException("tile of page to contain: " + titleTextStr, "");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to verify title of page contains: " + titleTextStr);
		}

		return false;
	}

	public boolean verifyAttribute(By locator, String propertyStr, String valueStr) {
		return this.verifyAttribute(locator, propertyStr, valueStr, secondsToTry);
	}

	public boolean verifyAttribute(By locator, String propertyStr, String valueStr, int timeoutInt) {
		logger.debug("DriverUtilBase.verifyAttribute(locator, propertyStr, valueStr, timeoutInt): " + locator.toString()
				+ ", " + propertyStr + ", " + valueStr + ", " + timeoutInt);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeoutInt);
			this.wdw.withMessage(String.format("Timed out waiting for the property to have value {%s}", valueStr));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.attributeToBe(locator, propertyStr, valueStr));
			return true;
		} catch (TimeoutException var6) {
			SeleniumException.throwTimedOutWhileWaitingException(
					" with attribute: " + propertyStr + " to have the value: " + valueStr, locator.toString());
		} catch (Exception var7) {
			SeleniumException.throwUnexpectedErrorException(var7, "Error while trying to verify the element: "
					+ locator.toString() + " with attribute: " + propertyStr + " to have the value: " + valueStr);
		}

		return false;
	}

	public boolean verifyAttributeContains(By locator, String propertyStr, String valueStr) {
		return this.verifyAttributeContains(locator, propertyStr, valueStr, secondsToTry);
	}

	public boolean verifyAttributeContains(By locator, String propertyStr, String valueStr, int timeoutInt) {
		logger.debug("DriverUtilBase.verifyAttributeContains(locator, propertyStr, valueStr, timeoutInt): "
				+ locator.toString() + ", " + propertyStr + ", " + valueStr + ", " + timeoutInt);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeoutInt);
			this.wdw.withMessage(String.format("Timed out waiting for the property to have value {%s}", locator));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.attributeContains(locator, propertyStr, valueStr));
			return true;
		} catch (TimeoutException var6) {
			SeleniumException.throwTimedOutWhileWaitingException(
					" with attribute: " + propertyStr + " to contain the value: " + valueStr, locator.toString());
		} catch (Exception var7) {
			SeleniumException.throwUnexpectedErrorException(var7, "Error while trying to verify the element: "
					+ locator.toString() + " with attribute: " + propertyStr + " to contain the value: " + valueStr);
		}

		return false;
	}

	public boolean verifyURL(String expectedUrlStr) {
		return this.verifyURL(expectedUrlStr, secondsToTry);
	}

	public boolean verifyURL(String expectedUrlStr, int timeoutInt) {
		logger.debug("DriverUtilBase.verifyUrl(expectedUrl, timeoutInt): " + expectedUrlStr + ", " + timeoutInt);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeoutInt);
			this.wdw.withMessage(String.format("Timed out waiting for the url to be {%s}", expectedUrlStr));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.urlToBe(expectedUrlStr));
			return true;
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be: " + expectedUrlStr, "current url");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to verify current the url is: " + expectedUrlStr);
		}

		return false;
	}

	public boolean verifyURLContains(String expectedUrlStr) {
		return this.verifyURLContains(expectedUrlStr, secondsToTry);
	}

	public boolean verifyURLContains(String expectedUrlStr, int timeoutInt) {
		logger.debug(
				"DriverUtilBase.verifyUrlContains(expectedUrl, timeoutInt): " + expectedUrlStr + ", " + timeoutInt);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeoutInt);
			this.wdw.withMessage(String.format("Timed out waiting for the url contains to be {%s}", expectedUrlStr));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.urlContains(expectedUrlStr));
			return true;
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" to contain: " + expectedUrlStr, "current url");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to verify current the url contains: " + expectedUrlStr);
		}

		return false;
	}

	public boolean verifyURLRegEx(String expectedUrlStr) {
		return this.verifyURLRegEx(expectedUrlStr, secondsToTry);
	}

	public boolean verifyURLRegEx(String expectedUrlStr, int timeoutInt) {
		logger.debug("DriverUtilBase.verifyURLRegEx(expectedUrl, timeoutInt): " + expectedUrlStr + ", " + timeoutInt);

		try {
			this.wdw = new WebDriverWait(this.driver, (long) timeoutInt);
			this.wdw.withMessage(String.format("Timed out waiting for the url matches to {%s}", expectedUrlStr));
			this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
			this.wdw.until(ExpectedConditions.urlMatches(expectedUrlStr));
			return true;
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be: " + expectedUrlStr, "current url");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to verify current the url is: " + expectedUrlStr);
		}

		return false;
	}

	public String getCSSValue(By locator, String cssParameter) {
		return this.getCSSValue(locator, cssParameter, secondsToTry);
	}

	public String getCSSValue(By locator, String cssParameter, int timeout) {
		logger.debug("DriverUtilBase.getCSSValue(locator, cssParameter, timeout): " + locator.toString() + ", "
				+ cssParameter + ", " + timeout);

		try {
			WebElement element = this.getWebElement(locator);
			return element.getCssValue(cssParameter).toString().trim();
		} catch (NoSuchElementException var5) {
			SeleniumException.throwNoSuchElementException(locator, "No such element");
		} catch (TimeoutException var6) {
			SeleniumException.throwTimedOutWhileWaitingException(
					" test to get the css value of parameter: " + cssParameter + " for element: " + locator.toString(),
					"");
		} catch (Exception var7) {
			SeleniumException.throwUnexpectedErrorException(var7,
					"Error while trying get the css value: " + cssParameter + " from element: " + locator.toString());
		}

		return null;
	}

	public boolean verifyAttributeExists(By locator, String attributeStr) {
		return this.verifyAttributeExists(locator, attributeStr, secondsToTry);
	}

	public boolean verifyAttributeExists(By locator, String attributeStr, int timeoutInt) {
		logger.debug("DriverUtilBase.verifyAttributeExists(locator, attributeStr, timeoutInt): " + locator.toString()
				+ ", " + attributeStr + ", " + timeoutInt);

		try {
			this.waitForElementToBeAppear(locator, timeoutInt);
			return this.getAttribute(locator, attributeStr) != null;
		} catch (NoSuchElementException var5) {
			SeleniumException.throwNoSuchElementException(locator, "No such element");
		} catch (TimeoutException var6) {
			SeleniumException.throwTimedOutWhileWaitingException(" to have the attribute: " + attributeStr,
					locator.toString());
		} catch (Exception var7) {
			SeleniumException.throwUnexpectedErrorException(var7,
					"Error while trying verify element: " + locator.toString() + " has the attribute: " + attributeStr);
		}

		return false;
	}

	public boolean verifyColor(By locator, String expectedColorStr) {
		logger.debug("DriverUtilBase.verifyColor(locator, expectedColorStr): " + locator.toString() + ", "
				+ expectedColorStr);

		try {
			String visibleColor = this.getCSSValue(locator, "color");
			String rgbaColor = "rgba(" + Color.decode(expectedColorStr).getRed() + ", "
					+ Color.decode(expectedColorStr).getGreen() + ", " + Color.decode(expectedColorStr).getBlue()
					+ ", 1)";
			return visibleColor.equals(rgbaColor);
		} catch (NoSuchElementException var5) {
			SeleniumException.throwNoSuchElementException(locator, "No such element");
		} catch (TimeoutException var6) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be the color: " + expectedColorStr,
					locator.toString());
		} catch (Exception var7) {
			SeleniumException.throwUnexpectedErrorException(var7,
					"Error while trying verify element: " + locator.toString() + " is the color: " + expectedColorStr);
		}

		return false;
	}

	public void verifyLink(String linkStr) {
		this.verifyLink(linkStr, secondsToTry);
	}

	public void verifyLink(String linkStr, int timeoutInt) {
		logger.debug("DriverUtilBase.verifyLink(linkStr, timeoutInt): " + linkStr + ", " + timeoutInt);

		try {
			this.waitForElementToBeAppear(By.linkText(linkStr), timeoutInt);
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" to a valid link", linkStr);
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying verify link: " + linkStr + " is valid");
		}

	}

	public boolean verifyMatcher(String textStr, String patternString) {
		logger.debug("DriverUtilBase.verifyMatcher(textStr, patternString): " + textStr + ", " + patternString);

		try {
			Pattern pattern = Pattern.compile(patternString);
			Matcher matcher = pattern.matcher(textStr);
			return matcher.matches();
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying verify regular expression: " + patternString + " matches the text: " + textStr);
			return false;
		}
	}

	public List<HeaderRow> getTableAsArrayWithHeader(By locator) {
		logger.debug("DriverUtilBase.getTableAsArrayWithHeader(locator): " + locator.toString());

		try {
			new ArrayList();
			new ArrayList();
			new ArrayList();
			new ArrayList();
			new ArrayList();
			List<HeaderRow> headerlist = new ArrayList();
			WebElement table = this.getWebElement(locator);
			List<WebElement> headerRow = table.findElements(By.tagName("tr"));
			int rowNum = 0;

			for (Iterator var10 = headerRow.iterator(); var10.hasNext(); ++rowNum) {
				WebElement hr = (WebElement) var10.next();
				HeaderRow headerdata = new HeaderRow(this);
				List<WebElement> headerColumn = hr.findElements(By.tagName("th"));
				List<HeaderColumn> headercolumnlist = new ArrayList();
				int colNum = 0;

				for (Iterator var15 = headerColumn.iterator(); var15.hasNext(); ++colNum) {
					WebElement hcolumndata = (WebElement) var15.next();
					HeaderColumn headercolumndata = new HeaderColumn(this);
					headercolumndata.columnName = "Column " + colNum;
					headercolumndata.columnValue = hcolumndata.getText();
					headercolumnlist.add(colNum, headercolumndata);
				}

				List<TBodyRows> tbodylist = new ArrayList();
				List<WebElement> tbodyRows = table.findElements(By.xpath("/tbody/tr"));
				int rowNum1 = 0;

				for (Iterator var35 = tbodyRows.iterator(); var35.hasNext(); ++rowNum1) {
					WebElement bodyRow = (WebElement) var35.next();
					TBodyRows bodyRows = new TBodyRows(this);
					List<WebElement> tbodyHead = bodyRow.findElements(By.xpath("th"));
					List<TBodyHead> tbhlist = new ArrayList();
					int colNum1 = 0;

					for (Iterator var22 = tbodyHead.iterator(); var22.hasNext(); ++colNum1) {
						WebElement tbhdata = (WebElement) var22.next();
						TBodyHead tbh1 = new TBodyHead(this);
						List<WebElement> tbodyColumns = bodyRow.findElements(By.xpath("td"));
						List<TBodyColumns> tbclist = new ArrayList();
						int colNum2 = 0;

						for (Iterator var27 = tbodyColumns.iterator(); var27.hasNext(); ++colNum2) {
							WebElement tbcdata = (WebElement) var27.next();
							TBodyColumns tbc1 = new TBodyColumns(this);
							tbc1.tBodycolumnName = "tBodycolumnName is " + colNum2;
							tbc1.tBodycolumnValue = "tBodycolumnValue is " + tbcdata.getText();
							tbclist.add(colNum2, tbc1);
						}

						tbh1.tBodyHeadName = "tBodyHeadName is " + colNum1;
						tbh1.tBodyHeadValue = "tBodyHeadValue is " + tbhdata.getText();
						tbh1.tBodyColumnsData = tbclist;
						tbhlist.add(colNum1, tbh1);
					}

					bodyRows.tBodyname = "TBodyRow is " + rowNum1;
					bodyRows.tBodyHeadData = tbhlist;
					tbodylist.add(rowNum1, bodyRows);
				}

				headerdata.headerName = "Header" + rowNum;
				headerdata.headerColumnsData = headercolumnlist;
				headerdata.tBodyRowsData = tbodylist;
				headerlist.add(rowNum, headerdata);
			}

			return headerlist;
		} catch (NoSuchElementException var30) {
			SeleniumException.throwNoSuchElementException(locator, "No such element");
		} catch (TimeoutException var31) {
			SeleniumException.throwTimedOutWhileWaitingException(
					" to get the content of the webtable including header using a by locator and return it as an arraylist",
					locator.toString());
		} catch (Exception var32) {
			SeleniumException.throwUnexpectedErrorException(var32,
					"Error while trying to get the content of the webtable including header using a by locator and return it as an arraylist, for element: "
							+ locator.toString());
		}

		return null;
	}

	public List<Row> getTableAsArrayWithoutHeader(By locator) {
		logger.debug("DriverUtilBase.getTableAsArrayWithoutHeader(locator): " + locator.toString());

		try {
			new ArrayList();
			new ArrayList();
			List<Row> tableData = new ArrayList();
			List<WebElement> rows = this.getWebElements(locator);
			int rowNum = 0;

			for (Iterator var6 = rows.iterator(); var6.hasNext(); ++rowNum) {
				WebElement row = (WebElement) var6.next();
				Row rowdata = new Row(this);
				List<WebElement> columns = row.findElements(By.xpath("td"));
				List<Column> listcloumns = new ArrayList();
				int colNumber = 0;

				for (Iterator var11 = columns.iterator(); var11.hasNext(); ++colNumber) {
					WebElement col = (WebElement) var11.next();
					Column coldata = new Column(this);
					coldata.columnName = "Column" + colNumber;
					coldata.columnValue = col.getText();
					listcloumns.add(colNumber, coldata);
				}

				rowdata.rowName = "RowHeader" + rowNum;
				rowdata.columns = listcloumns;
				tableData.add(rowNum, rowdata);
			}

			return tableData;
		} catch (NoSuchElementException var14) {
			SeleniumException.throwNoSuchElementException(locator, "No such element");
		} catch (TimeoutException var15) {
			SeleniumException.throwTimedOutWhileWaitingException(
					" to get the content of the webtable without header using a by locator and return it as an arraylist",
					locator.toString());
		} catch (Exception var16) {
			SeleniumException.throwUnexpectedErrorException(var16,
					"Error while trying to get the content of the webtable without header using a by locator and return it as an arraylist, for element: "
							+ locator.toString());
		}

		return null;
	}

	public int getNoOfRows(By locator) {
		logger.debug("DriverUtilBase.getNoOfRows(locator): " + locator.toString());

		try {
			WebElement table = this.getWebElement(locator);
			List<WebElement> tableRows = table.findElements(By.xpath("//tr"));
			return tableRows.size();
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "No such element");
		} catch (TimeoutException var5) {
			SeleniumException.throwTimedOutWhileWaitingException(
					" test to get number of rows in the table for element: " + locator.toString(), "");
		} catch (Exception var6) {
			SeleniumException.throwUnexpectedErrorException(var6,
					"Error while trying to get number of rows in the table for element: " + locator.toString());
		}

		return 0;
	}

	public int getNoOfCols(By locator) {
		logger.debug("DriverUtilBase.getNoOfCols(locator): " + locator.toString());

		try {
			WebElement table = this.getWebElement(locator);
			List<WebElement> tableCols = table.findElements(By.tagName("td"));
			return tableCols.size();
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "No such element");
		} catch (TimeoutException var5) {
			SeleniumException.throwTimedOutWhileWaitingException(
					" test to get number of columns in the table for element: " + locator.toString(), "");
		} catch (Exception var6) {
			SeleniumException.throwUnexpectedErrorException(var6,
					"Error while trying to get number of columns in the table for element: " + locator.toString());
		}

		return 0;
	}

	public boolean tableShouldContain(By locator, String text) {
		logger.debug("DriverUtilBase.tableShouldContain(locator, text): " + locator.toString() + ", " + text);

		try {
			WebElement table = this.getWebElement(locator);
			return table.getText().contains(text);
		} catch (NoSuchElementException var4) {
			SeleniumException.throwNoSuchElementException(locator, "No such element");
		} catch (TimeoutException var5) {
			SeleniumException.throwTimedOutWhileWaitingException(" to contain: " + text, locator.toString());
		} catch (Exception var6) {
			SeleniumException.throwUnexpectedErrorException(var6,
					"Error while trying to verify: " + locator.toString() + " contains " + text);
		}

		return false;
	}

	public String getTableCellText(By locator, int rowId, int colId) {
		logger.debug("DriverUtilBase.getTableCell(locator, rowId, colId): " + locator.toString() + ", " + rowId + ", "
				+ colId);

		try {
			List<HeaderRow> tableData = this.getTableAsArrayWithHeader(locator);
			return ((HeaderColumn) ((HeaderRow) tableData.get(rowId)).headerColumnsData.get(colId)).columnValue;
		} catch (NoSuchElementException var5) {
			SeleniumException.throwNoSuchElementException(locator, "No such element");
		} catch (TimeoutException var6) {
			SeleniumException.throwTimedOutWhileWaitingException(
					" test to get the value in table " + locator.toString() + " at cell: " + rowId + " " + colId, "");
		} catch (Exception var7) {
			SeleniumException.throwUnexpectedErrorException(var7, "Error while trying to get the value in table "
					+ locator.toString() + " at cell: " + rowId + " " + colId);
		}

		return null;
	}

	public Set<Cookie> getCookies() {
		Set cookies = null;

		try {
			cookies = this.driver.manage().getCookies();
		} catch (TimeoutException var3) {
			SeleniumException.throwTimedOutWhileWaitingException(" webdriver to get the set of cookies", "");
		} catch (Exception var4) {
			SeleniumException.throwUnexpectedErrorException(var4,
					"Error while trying to get the set of all cookies from the web driver");
		}

		return cookies;
	}

	public Cookie getCookieByName(String cookieName) {
		Cookie cookie = null;

		try {
			cookie = this.driver.manage().getCookieNamed(cookieName);
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" webdriver to get the cookie by name: " + cookieName,
					"");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to get the cookie by name: " + cookieName);
		}

		return cookie;
	}

	public void addCookie(Cookie cookie) {
		try {
			this.driver.manage().addCookie(cookie);
		} catch (TimeoutException var3) {
			SeleniumException.throwTimedOutWhileWaitingException(" webdriver to add the cookie: " + cookie.getName(),
					"");
		} catch (Exception var4) {
			SeleniumException.throwUnexpectedErrorException(var4,
					"Error while trying to add the cookie: " + cookie.getName());
		}

	}

	public void addCookie(String name, String value) {
		try {
			Cookie newCookie = new Cookie(name, value);
			this.driver.manage().addCookie(newCookie);
		} catch (TimeoutException var4) {
			SeleniumException.throwTimedOutWhileWaitingException(
					" webdriver to add the cookie with name: " + name + " and value: " + value, "");
		} catch (Exception var5) {
			SeleniumException.throwUnexpectedErrorException(var5,
					"Error while trying to add the cookie with name: " + name + " and value: " + value);
		}

	}

	public void deleteCookie(Cookie cookie) {
		try {
			this.driver.manage().deleteCookieNamed(cookie.getName());
		} catch (TimeoutException var3) {
			SeleniumException.throwTimedOutWhileWaitingException(" webdriver to delete the cookie: " + cookie.getName(),
					"");
		} catch (Exception var4) {
			SeleniumException.throwUnexpectedErrorException(var4,
					"Error while trying to delete the cookie: " + cookie.getName());
		}

	}

	public void deleteCookie(String cookieName) {
		try {
			this.driver.manage().deleteCookieNamed(cookieName);
		} catch (TimeoutException var3) {
			SeleniumException
					.throwTimedOutWhileWaitingException(" webdriver to delete the cookie by name: " + cookieName, "");
		} catch (Exception var4) {
			SeleniumException.throwUnexpectedErrorException(var4,
					"Error while trying to delete the cookie by name: " + cookieName);
		}

	}

	public void deleteAllCookies() {
		try {
			this.driver.manage().deleteAllCookies();
		} catch (TimeoutException var2) {
			SeleniumException.throwTimedOutWhileWaitingException(" webdriver to delete all cookies", "");
		} catch (Exception var3) {
			SeleniumException.throwUnexpectedErrorException(var3,
					"Error while trying to delete all cookies in web driver");
		}

	}

	public boolean isAndroid() {
		logger.debug("DriverUtilBase.isAndroid()");

		try {
			Capabilities actualCapabilities = ((RemoteWebDriver) this.driver).getCapabilities();
			System.out.println("Platform name:" + actualCapabilities.getPlatform().toString());
			return actualCapabilities.getPlatform().is(Platform.ANDROID);
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2,
					"Error while trying to determine if the platform is ANDROID");
			return false;
		}
	}

	public boolean isIOS() {
		logger.debug("DriverUtilBase.isIOS()");

		try {
			Capabilities actualCapabilities = ((RemoteWebDriver) this.driver).getCapabilities();
			return actualCapabilities.getPlatform().is(Platform.IOS);
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2,
					"Error while trying to determine if the platform is iOS");
			return false;
		}
	}

	public boolean isMAC() {
		logger.debug("DriverUtilBase.isMAC()");

		try {
			Capabilities actualCapabilities = ((RemoteWebDriver) this.driver).getCapabilities();
			return actualCapabilities.getPlatform().is(Platform.MAC);
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2,
					"Error while trying to determine if the platform is MAC");
			return false;
		}
	}

	public boolean isXP() {
		logger.debug("DriverUtilBase.isXP()");

		try {
			Capabilities actualCapabilities = ((RemoteWebDriver) this.driver).getCapabilities();
			return actualCapabilities.getPlatform().is(Platform.XP);
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2,
					"Error while trying to determine if the platform is XP");
			return false;
		}
	}

	public boolean isWIN10() {
		logger.debug("DriverUtilBase.isWIN10()");

		try {
			Capabilities actualCapabilities = ((RemoteWebDriver) this.driver).getCapabilities();
			return actualCapabilities.getPlatform().is(Platform.WIN10);
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2,
					"Error while trying to determine if the platform is WIN10");
			return false;
		}
	}

	public void clickWithPerfectoOCR(String contentStr) {
		HashMap targetObject = new HashMap();

		try {
			targetObject.put("content", contentStr);
			JavascriptExecutor executor = this.getJavascriptExecutor();
			executor.executeScript("mobile:text:select", new Object[]{targetObject});
		} catch (Exception var4) {
			SeleniumException.throwTimedOutWhileWaitingException(" Unable to click on the identified Text", "");
		}

	}

	public String getNetworkLogChrome() {
		logger.debug("DriverUtilBase.getNetworkLogChrome()");
		if (!this.isChrome()) {
			logger.debug(
					"DriverUtilBase.getNetworkLogChrome() - Should only be called when the current browser is set to Chrome, will not work otherwise.");
			return "";
		} else {
			String networkLog = "";
			LogEntries netlogs = this.driver.manage().logs().get("performance");

			LogEntry logs;
			for (Iterator var3 = netlogs.iterator(); var3.hasNext(); networkLog = networkLog + logs.getMessage()) {
				logs = (LogEntry) var3.next();
			}

			return networkLog;
		}
	}

	public void openNewTab(String url) {
		try {
			JavascriptExecutor executor = this.getJavascriptExecutor();
			executor.executeScript("window.open(arguments[0])", new Object[]{url});
		} catch (Exception var3) {
			SeleniumException.throwUnexpectedErrorException(var3,
					String.format("Error while opening new window at " + url));
		}

	}

	public int getNewestWindowID() {
		logger.debug("DriverUtilBase.getNewestWindowID");
		int windowId = 0;

		try {
			windowId = this.driver.getWindowHandles().size() - 1;
		} catch (Exception var3) {
			SeleniumException.throwUnexpectedErrorException(var3, "Error while attempting to get newest window ID");
		}

		return windowId;
	}

	public void switchToWindow(int id) {
		this.switchToWindow(id, secondsToTry);
	}

	public void switchToWindow(int id, int timeout) {
      logger.debug("DriverUtilBase.switchToWindow");

      try {
         this.wdw = new WebDriverWait(this.driver, (long)timeout);
         this.wdw.withMessage(String.format("Timed out waiting for new window to be open"));
         this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
         this.wdw.until(new 4(this, id));
         Set<String> windowHandles = this.driver.getWindowHandles();
         String[] handlesArray = (String[])windowHandles.toArray(new String[0]);
         this.driver.switchTo().window(handlesArray[id]);
      } catch (Exception var5) {
         SeleniumException.throwUnexpectedErrorException(var5, "Error while attempting to switch to window id:" + id + ". Window was not found.");
      }

   }

	public void switchToLastOpenedWindow() {
		logger.debug("DriverUtilBase.switchToLastOpenedWindow");

		try {
			int id = this.driver.getWindowHandles().size() - 1;
			Set<String> windowHandles = this.driver.getWindowHandles();
			String[] handlesArray = (String[]) windowHandles.toArray(new String[0]);
			this.driver.switchTo().window(handlesArray[id]);
		} catch (Exception var4) {
			SeleniumException.throwUnexpectedErrorException(var4,
					"Error while attempting to switch to last opened window");
		}

	}

	public boolean waitForNumberOfWindowsToBeEqualTo(int numberOfWindows) {
		return this.waitForNumberOfWindowsToBeEqualTo(numberOfWindows, secondsToTry);
	}

	public boolean waitForNumberOfWindowsToBeEqualTo(int numberOfWindows, int timeout) {
      logger.debug("DriverUtilBase.waitForNumberOfWindowsToBeEqualTo");

      try {
         this.wdw = new WebDriverWait(this.driver, (long)timeout);
         this.wdw.withMessage(String.format("Timed out waiting for the number of windows to be equal '%s'", numberOfWindows));
         this.wdw.pollingEvery(1L, TimeUnit.SECONDS);
         return (Boolean)this.wdw.until(new 5(this, numberOfWindows));
      } catch (Exception var4) {
         SeleniumException.throwUnexpectedErrorException(var4, String.format("Error while waiting for number of windows to be equal to '%s'", numberOfWindows));
         return false;
      }
   }

	public void closeWindow() {
		logger.debug("DriverUtilBase.closeWindow");

		try {
			this.driver.close();
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2, "Error while closing the window");
		}

	}

	public void switchToNewTab() {
		logger.debug("DriverUtilBase.switchToNewTab");

		try {
			((JavascriptExecutor) this.driver).executeScript("window.open()", new Object[0]);
			ArrayList<String> tabs = new ArrayList(this.driver.getWindowHandles());
			this.driver.switchTo().window((String) tabs.get(tabs.size() - 1));
		} catch (Exception var2) {
			SeleniumException.throwUnexpectedErrorException(var2, "Error while switching to a new tab");
		}

	}

	public void switchTabByIndex(int index) {
		logger.debug("DriverUtilBase.switchTabByIndex");

		try {
			ArrayList<String> tabs = new ArrayList(this.driver.getWindowHandles());
			this.driver.switchTo().window((String) tabs.get(index));
		} catch (Exception var3) {
			SeleniumException.throwUnexpectedErrorException(var3,
					String.format("Error while switching to a new tab by index '%s'", index));
		}

	}

	public String getCurrentWindowHandle() {
		logger.debug("DriverUtilBase.getCurrentWindowHandle");
		String windowHandle = "";

		try {
			windowHandle = this.driver.getWindowHandle();
		} catch (Exception var3) {
			SeleniumException.throwUnexpectedErrorException(var3,
					"Error, could not get the handle of the current window");
		}

		return windowHandle;
	}

	public void switchToWindowWithHandle(String windowHandle) {
		logger.debug("DriverUtilBase.switchToWindowWithHandle");

		try {
			this.driver.switchTo().window(windowHandle);
		} catch (Exception var3) {
			SeleniumException.throwUnexpectedErrorException(var3,
					"Error could not switch to the window with handle: " + windowHandle);
		}

	}

	public String getCurrentWindowTitle() {
		logger.debug("DriverUtilBase.getCurrentWindowTitle");
		String pageTitle = "";

		try {
			pageTitle = this.driver.getTitle();
		} catch (Exception var3) {
			SeleniumException.throwUnexpectedErrorException(var3,
					"Error could not get the title of the current window");
		}

		return pageTitle;
	}

	public void closeAllWindows() {
		logger.debug("DriverUtilBase.closeAllWindows");

		try {
			Set<String> windowHandles = this.driver.getWindowHandles();
			String[] handlesArray = (String[]) windowHandles.toArray(new String[0]);

			for (int i = handlesArray.length - 1; i >= 0; --i) {
				this.switchToWindowWithHandle(handlesArray[i]);
				this.closeWindow();
			}
		} catch (Exception var4) {
			SeleniumException.throwUnexpectedErrorException(var4, "Error could not close all of the windows");
		}

	}

	public void closeAllWindowsExceptMain() {
		logger.debug("DriverUtilBase.closeAllWindowsExceptMain");

		try {
			Set<String> windowHandles = this.driver.getWindowHandles();
			String[] handlesArray = (String[]) windowHandles.toArray(new String[0]);

			for (int i = handlesArray.length - 1; i >= 1; --i) {
				this.switchToWindowWithHandle(handlesArray[i]);
				this.closeWindow();
			}
		} catch (Exception var4) {
			SeleniumException.throwUnexpectedErrorException(var4,
					"Error could not close all of the windows except main");
		}

	}

	public void setWindowSize(int width, int height) {
		try {
			this.driver.manage().window().setSize(new Dimension(width, height));
			logger.debug("Invoking {} ", this.getClass().getName() + ".setWindowSize()");
		} catch (Exception var4) {
			SeleniumException.throwUnexpectedErrorException(var4, "Error: could not change the windows size");
		}

	}

	public Dimension getWindowSize() {
		Dimension windowSize = null;

		try {
			windowSize = this.driver.manage().window().getSize();
		} catch (Exception var3) {
			SeleniumException.throwUnexpectedErrorException(var3, "Error: could not get the windows size");
		}

		return windowSize;
	}

	public String getColor(By locator, String colorType) {
		String hex = null;
		logger.debug("DriverUtilBase.getColor(locator, colorType): " + locator.toString() + "," + colorType);

		try {
			String colorStr = this.getCSSValue(locator, colorType);
			ConfigXMLReader configXmlReader = new ConfigXMLReader("config/config.xml");
			String browserNameStr = configXmlReader
					.getAttributeValue("configuration.targetMediums.targetMedium.browserTested", "webBrowser");
			String[] rgb;
			if (browserNameStr.equalsIgnoreCase("firefox")) {
				rgb = colorStr.replace("rgb(", "").replace(")", "").split(", ");
			} else {
				rgb = colorStr.replace("rgba(", "").replace(")", "").split(", ");
			}

			hex = String.format("#%02x%02x%02x", Integer.parseInt(rgb[0]), Integer.parseInt(rgb[1]),
					Integer.parseInt(rgb[2]));
			if (!StringUtils.isEmpty(colorStr)) {
				return hex;
			}

			logger.error("Invalid Color Attribute");
		} catch (NoSuchElementException var8) {
			SeleniumException.throwNoSuchElementException(locator, "No such color");
		} catch (TimeoutException var9) {
			SeleniumException.throwTimedOutWhileWaitingException(" to be the color: " + colorType, locator.toString());
		}

		return null;
	}

	public void rightClickWebElement(By locator, int indexNumber) {
		logger.debug("DriverUtilBase.rightClickWebElement(locator): " + locator.toString() + " at index number "
				+ indexNumber + "from context menu");

		try {
			WebElement element = this.getWebElement(locator);
			Actions action = new Actions(this.driver);
			action.contextClick(element).build().perform();
			Robot robot = new Robot();

			for (int i = 0; i <= indexNumber; ++i) {
				robot.keyPress(40);
			}

			robot.keyRelease(10);
			robot.keyPress(10);
		} catch (Exception var7) {
			SeleniumException.throwUnexpectedErrorException(var7, "Error while trying to right click element: "
					+ locator.toString() + " at index number " + indexNumber + " from context menu");
		}

	}

	public File takeScreenshot(String filePath, Boolean longScreenshot) {
		logger.debug("DriverUtilBase.takeScreenshot");
		FileOutputStream output = null;
		File file = null;

		try {
			file = new File(filePath);
			BufferedImage screenshotImage = longScreenshot
					? (new AShot()).shootingStrategy(ShootingStrategies.viewportPasting(1000))
							.takeScreenshot(this.driver).getImage()
					: (new AShot()).shootingStrategy(ShootingStrategies.simple()).takeScreenshot(this.driver)
							.getImage();
			output = new FileOutputStream(filePath);
			ImageIO.write(screenshotImage, "png", output);
			File var6 = file;
			return var6;
		} catch (Exception var16) {
			SeleniumException.throwCannotCompleteActionException("Cannot complete taking a screenshot", var16);
		} finally {
			try {
				output.close();
			} catch (IOException var15) {
				SeleniumException.throwCannotCompleteActionException("Cannot complete taking a screenshot", var15);
			}

		}

		return file;
	}

	public String getErrorCode() {
		return this.checkElementPresent(By.className("error-code"))
				? this.driver.findElement(By.className("error-code")).getText()
				: "";
	}

	public String getBorwserVersion() {
		Capabilities capabilities = ((RemoteWebDriver) this.driver).getCapabilities();
		return capabilities.getVersion();
	}

	public void setValue(By locator, String value) {
		logger.debug("DriverUtilBase.setValue(locator): " + locator.toString());

		try {
			WebElement element = this.getWebElement(locator);
			JavascriptExecutor executor = this.getJavascriptExecutor();
			executor.executeScript("arguments[0].value='" + value + "';", new Object[]{element});
		} catch (NoSuchElementException var5) {
			SeleniumException.throwNoSuchElementException(locator, "No such element found");
		} catch (Exception var6) {
			SeleniumException.throwCannotCompleteActionException(
					"Unable to disable element with javascript: " + locator.toString(), var6);
		}

	}
}
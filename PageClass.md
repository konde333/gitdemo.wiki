package com.manulife.automation.ciam.pages.web;


import java.util.ArrayList;

import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
import org.openqa.selenium.By;

import com.manulife.automation.ciam.base.BaseTest;
import com.manulife.automation.ciam.common.CommonMethods;
import com.manulife.automation.ciam.utils.DriverUtil;
import com.manulife.automation.selenium_core.utils.reports.ExtentManager;
import com.relevantcodes.extentreports.LogStatus;


public class AccountSelectionPage extends BaseTest {
	protected static final Logger Logger = LogManager.getLogger(AccountSelectionPage.class.getName());
	private DriverUtil driverUtil;
	private CommonMethods commonMethods;
	
	public static final String acctSelectionHeaderTextLocator = "//*[@aria-label='Content-Header']//h1";
	//*[@aria-label='Connected Accounts successfully']//div
	public static final String connectedAccountsTextLocator = "//*[@aria-label='Connected Accounts successfully']//div | //div[@class='sc-hiKfDv bULOAl']";
	public static final String connectedAccountsTilesLocator = "//div[@aria-label='customer'] | //*[@class='sc-uxdHp fiDOnB']";
	public static final String accountTypeLocator = "//*[@class='sc-biJonm ernndx']//span";	
	public static final String goButtonLocator = "//div[@aria-label='customer']//button | //*[@class='sc-uxdHp fiDOnB']//button";
	public static final String connectAnotherAccountText1Locator = "(//*[@aria-label='ConnectAnotherAccount']//span)[1]";
	public static final String connectAnotherAccountText2Locator = "(//*[@aria-label='ConnectAnotherAccount']//span)[2]";
	public static final String connectButtonLocator = "//*[@arial-label='ConnectAnotherAccount']//button";
	public static final String switchProductsLocator = "//*[@aria-label='BacktoproductSelection']//button";
	
	
	public AccountSelectionPage(DriverUtil driverUtil) throws Exception {
		this.driverUtil = driverUtil;
		commonMethods = new CommonMethods(driverUtil);		
	}
	
	public boolean verifyAccountsPageDisplayed() throws Exception {
		driverUtil.waitForElementToBeVisible(By.xpath(acctSelectionHeaderTextLocator), 90);
		boolean actValue =  driverUtil.verifyElementPresent(By.xpath(acctSelectionHeaderTextLocator));
		
		if (actValue == true) {
			ExtentManager.reportlog(LogStatus.INFO, "Account selection Page displayed" , true);
		}else {
			ExtentManager.reportlog(LogStatus.INFO, "Unable to navigate to Account Selection Page" , true);
		}
		return actValue;
	}
	
	public String verifyConnectedAccountsText() throws Exception {
		driverUtil.verifyElementVisible(By.xpath(connectedAccountsTextLocator), 120);
		String connectedAccountsMsg = driverUtil.getText(By.xpath(connectedAccountsTextLocator), 90);
		ExtentManager.reportlog(LogStatus.INFO, "Accounts page : " + connectedAccountsMsg, true);
		return connectedAccountsMsg.trim();
	}

	public void selectConnectedAccount(String accountType) throws Exception {
		commonMethods.waitForPageToLoad(60);
		driverUtil.waitForElementToBeVisible(By.xpath(connectedAccountsTilesLocator), 90);
		int elementsCount = driverUtil.countNumberOfElements(By.xpath(connectedAccountsTilesLocator));
		for (int i =1;i<=elementsCount;i++) {
			String elementText = driverUtil.getElementText(By.xpath("(" + connectedAccountsTilesLocator + ")[" +i+ "]"));
			if(elementText.contains(accountType)) {
				driverUtil.clickwithWebDriver(By.xpath("(" + goButtonLocator + ")["+ i +"]"));
				break;
			}			
		}
		ExtentManager.reportlog(LogStatus.INFO, "Account Selected" , true);
	}
	
	public boolean validateAccountTypeText() throws Exception {
		driverUtil.verifyElementVisible(By.xpath(accountTypeLocator));
		String actValue = driverUtil.getText(By.xpath(accountTypeLocator));
		if(actValue.equals(BaseTest.getValue("accountTypeGroupRetirement")) | actValue.equals(BaseTest.getValue("accountTypeVIPRoom"))) {
			ExtentManager.reportlog(LogStatus.INFO, "Account Type : " , true);
			return true;			
		}else {
			ExtentManager.reportlog(LogStatus.INFO, "Account Type : " , true);
			return false;
		}		
	}
	
	public String validateGoButton() throws Exception {
		driverUtil.verifyElementVisible(By.xpath(goButtonLocator));
		String actValue = driverUtil.getText(By.xpath(goButtonLocator));
		ExtentManager.reportlog(LogStatus.INFO, "Go Button : " + actValue, true);
		return actValue.trim();	
	}
	
	public String validateConnectAnotherAccountText1() throws Exception {
		driverUtil.verifyElementVisible(By.xpath(connectAnotherAccountText1Locator));
		String actValue = driverUtil.getText(By.xpath(connectAnotherAccountText1Locator));
		ExtentManager.reportlog(LogStatus.INFO, "Text1 : " + actValue, true);
		return actValue.trim();
	}
	
	public String validateConnectAnotherAccountText2() throws Exception {
		driverUtil.verifyElementVisible(By.xpath(connectAnotherAccountText2Locator));
		String actValue = driverUtil.getText(By.xpath(connectAnotherAccountText2Locator));
		ExtentManager.reportlog(LogStatus.INFO, "Text2 : " + actValue, true);
		return actValue.trim();
	}
	
	public String validateConnectButton() throws Exception {
		driverUtil.verifyElementVisible(By.xpath(connectButtonLocator));
		String actValue = driverUtil.getText(By.xpath(connectButtonLocator));
		ExtentManager.reportlog(LogStatus.INFO, "Connect Button : " + actValue, true);
		return actValue.trim();
	}
	
	public String validateSwitchProductsButton() throws Exception {
		driverUtil.verifyElementVisible(By.xpath(switchProductsLocator));
		String actValue = driverUtil.getText(By.xpath(switchProductsLocator));
		ExtentManager.reportlog(LogStatus.INFO, "switchProducts Button : " + actValue, true);
		return actValue.trim();
	}
}

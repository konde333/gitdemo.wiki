package com.manulife.automation.ciam.UI.tests.accountSelection;

import java.lang.reflect.Method;
import java.util.Map;

import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
import org.testng.Assert;
import org.testng.annotations.DataProvider;
import org.testng.annotations.Test;

import com.manulife.automation.ciam.base.BaseTest;
import com.manulife.automation.ciam.common.TestType;
import com.manulife.automation.ciam.pages.web.AccountSelectionPage;
import com.manulife.automation.ciam.pages.web.FullRegistrationPage;
import com.manulife.automation.ciam.pages.web.IntroductionPage1;
import com.manulife.automation.ciam.pages.web.IntroductionPage2;
import com.manulife.automation.ciam.pages.web.LegacyPage;
import com.manulife.automation.ciam.pages.web.LoginPage;
import com.manulife.automation.ciam.pages.web.SoftRegistrationPage;
import com.manulife.automation.ciam.pages.web.WelcomePage;
import com.manulife.automation.datareader.ExcelUtil;
import com.manulife.automation.selenium_core.driver.web.DriverBuilder;


public class AcctSelectionAdvisorMPSTest extends BaseTest {
	
	private static Logger logger = LogManager.getLogger(AcctSelectionAdvisorMPSTest.class.getName());	
	ExcelUtil excelUtil = new ExcelUtil("src/test/resources/testdata/CiamTestdataSheet_" + DriverBuilder.getEnvironment() + ".xlsx");	
	
	@DataProvider(name = "readDataFromExcel")
	public Object[][] getExcelDatafromSheet(Method method) throws Exception {
		Object[][] testObjArray = excelUtil.getAllMatchingTestCases("AdvisorMPSTest", method.getName().toString());
		return (testObjArray);
	}
	
	@Override
	public void initializeTest() throws Exception {
		initProperties(getLanguage());
		//loadEndpoint(DriverBuilder.getEnvironment());
		if (getLanguage().equalsIgnoreCase("english")) {
			super.initializeTest("en", "ciamUrlEng");
		} else if (getLanguage().equalsIgnoreCase("french")) {
			super.initializeTest("fr", "ciamUrlFr");
		}
	}
	
	@Test(dataProvider = "readDataFromExcel", groups = { TestType.SMOKE,TestType.REGRESSION,TestType.ADVISOR, TestType.MPS, TestType.ACCOUNTSELECTION}, description = "Soft Registration Acct Selection", alwaysRun = true, priority = 0)
	public void softReg_advisorMPS_verifyFlowAcctSelectionToGRSHomePage(Map<String, String> data) throws Exception {
		WelcomePage welcomePage = new WelcomePage(driverUtil);
		welcomePage.selectRealm(data.get("realmType"));
		IntroductionPage1 introductionPage1 = new IntroductionPage1(driverUtil);
		introductionPage1.clickContinueButton();
		IntroductionPage2 introductionPage2 = new IntroductionPage2(driverUtil);
		introductionPage2.clickSignInButton();
		LoginPage loginPage = new LoginPage(driverUtil);
		loginPage.login(data.get("ciamUsername"), data.get("ciamPassword"));
		loginPage.navigateToSoftRegistrationPage();
		SoftRegistrationPage  softRegistrationPage = new SoftRegistrationPage(driverUtil);
		softRegistrationPage.softRegLogin(data.get("userID"), data.get("password"));
		softRegistrationPage.clickOnTermsandConditionsLink();
		softRegistrationPage.acceptTermsandConditions();
		softRegistrationPage.clickConnectButton();
		AccountSelectionPage  accountSelectionPage = new AccountSelectionPage(driverUtil);
		accountSelectionPage.verifyAccountsPageDisplayed();
		accountSelectionPage.selectConnectedAccount(data.get("accountType"));
		LegacyPage legacyPage = new LegacyPage(driverUtil);
		legacyPage.navigateToHomePage(data);
		boolean actualResult = legacyPage.verifyGRSHomePageDisplayed(data.get("homePageUrl"));
		Assert.assertTrue(actualResult, "GRS Home page is not displayed");
	}
	
	@Test(dataProvider = "readDataFromExcel", groups = { TestType.SMOKE,TestType.REGRESSION,TestType.ADVISOR, TestType.MPS, TestType.ACCOUNTSELECTION}, description = "Full Registration Acct Selection", alwaysRun = true, priority = 0)
	public void fullReg_advisorMPS_verifyFlowAcctSelectionToGRSHomePage(Map<String, String> data) throws Exception {
		WelcomePage welcomePage = new WelcomePage(driverUtil);
		welcomePage.selectRealm(data.get("realmType"));
		IntroductionPage1 introductionPage1 = new IntroductionPage1(driverUtil);
		introductionPage1.clickContinueButton();
		IntroductionPage2 introductionPage2 = new IntroductionPage2(driverUtil);
		introductionPage2.clickSignInButton();
		LoginPage loginPage = new LoginPage(driverUtil);
		loginPage.login(data.get("ciamUsername"), data.get("ciamPassword"));
		loginPage.navigateToSoftRegistrationPage();
		SoftRegistrationPage  softRegistrationPage = new SoftRegistrationPage(driverUtil);
		softRegistrationPage.clickGetStartedButton();
		FullRegistrationPage fullRegistrationPage= new FullRegistrationPage(driverUtil);
		fullRegistrationPage.fullRegLogin(data.get("registrationID"), data.get("registrationKey"));
		fullRegistrationPage.clickOnTermsandConditionsLink();
		fullRegistrationPage.acceptTermsandConditions();
		fullRegistrationPage.clickRegisterButton();
		AccountSelectionPage  accountSelectionPage = new AccountSelectionPage(driverUtil);
		accountSelectionPage.verifyAccountsPageDisplayed();
		accountSelectionPage.selectConnectedAccount(data.get("accountType"));
		LegacyPage legacyPage = new LegacyPage(driverUtil);
		legacyPage.navigateToHomePage(data);
		boolean actualResult = legacyPage.verifyGRSHomePageDisplayed(data.get("homePageUrl"));
		Assert.assertTrue(actualResult, "GRS Home page is not displayed");
	}

}

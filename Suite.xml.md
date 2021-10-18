<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name="BrowserAdvisorSuite" parallel="methods" thread-count="1"
	data-provider-thread-count="1">
	<test name="WelcomePageTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.welcome.WelcomeTest"></class>		   
		</classes>
    </test>
	<test name="Intro1AdvisorTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.introduction1.Intro1AdvisorTest"></class>
		 </classes>
    </test>
    <test name="Intro2AdvisorTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.introduction2.Intro2AdvisorTest"></class>
		 </classes>
    </test>
	<test name="LoginAdvisorTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.login.LoginAdvisorTest"></class>
		 </classes>
    </test>
	 <test name="SoftRegAdvisorMPSTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.softRegistration.SoftRegAdvisorMPSTest"></class>
		 </classes>
    </test>
    <test name="SoftRegAdvisorSLXTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.softRegistration.SoftRegAdvisorSLXTest"></class>
		 </classes>
    </test>
    <test name="SoftRegAdvisorUIValidation">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.softRegistration.SoftRegAdvisorUIvalidation"></class>
		 </classes>
    </test>
	<test name="FullRegAdvisorMPSTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.fullRegistration.FullRegAdvisorMPSTest"></class>
		 </classes>
    </test>
    <test name="FullRegAdvisorSLXTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.fullRegistration.FullRegAdvisorSLXTest"></class>
		 </classes>
    </test>
    <test name="FullRegAdvisorUIValidation">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.fullRegistration.FullRegAdvisorUIvalidation"></class>
		 </classes>
    </test>
    <test name="AccountSelectionAdvisorMPSTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.accountSelection.AcctSelectionAdvisorMPSTest"></class>
		 </classes>
    </test>
     <test name="AccountSelectionAdvisorSLXTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.accountSelection.AcctSelectionAdvisorSLXTest"></class>
		 </classes>
    </test>
    <test name="ManageIDAdvisorMPSTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.manageID.ManageIDAdvisorMPSTest"></class>
		 </classes>
    </test>
     <test name="ManageIDAdvisorSLXTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.manageID.ManageIDAdvisorSLXTest"></class>
		 </classes>
    </test>
     <test name="SwitchProductAdvisorMPSTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.switchProduct.ProductAdvisorMPSTest"></class>
		 </classes>
    </test>
     <test name="SwitchProductAdvisorSLXTest">
		<classes>
		    <class name="com.manulife.automation.ciam.UI.tests.switchProduct.ProductAdvisorSLXTest"></class>
		 </classes>
    </test>
</suite> 

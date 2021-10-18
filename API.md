package com.manulife.automation.ciam.common;


import io.restassured.http.Cookies;
import io.restassured.response.Response;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.Map;

import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
import org.json.JSONObject;
import org.jsoup.HttpStatusException;
import com.manulife.automation.ciam.base.BaseTest;
import com.manulife.automation.selenium_core.utils.reports.ExtentManager;
import com.relevantcodes.extentreports.LogStatus;

import static io.restassured.RestAssured.given;

public class API {
	private static Logger logger = LogManager.getLogger(API.class.getName());
	
	public static Cookies cookieslog;
	public static String authId;
	public static String code;
	public static String tokenId;
	
	
	public static String ciamLoginInitialize(String ciamUrl, String realmType,String authIndexValue )
			throws HttpStatusException {

		Response response = given().log().all()
				.queryParam("authIndexType", "service")
				.queryParam("authIndexValue", authIndexValue)
				.header("Content-Type", "application/json")
				.when().log().all()
				.post(ciamUrl + "json/realms/root/realms/"+realmType+"/authenticate")
				.then().log().all()
				.assertThat().statusCode(200).extract().response();

		authId = response.getBody().jsonPath().getString("authId");
		return authId;
	}
	
	public static String ciamLoginCredentials(String ciamUrl, String realmType,String authIndexValue,String username, String password )
			throws HttpStatusException {
		
		String payload = "{\"authId\":\""+ authId +"\",\"callbacks\":[{\"type\":\"NameCallback\",\"output\":[{\"name\":\"prompt\",\"value\":\"User Name\"}],\"input\":[{\"name\":\"IDToken1\",\"value\":\""+username+"\"}],\"_id\":0},{\"type\":\"PasswordCallback\",\"output\":[{\"name\":\"prompt\",\"value\":\"Password\"}],\"input\":[{\"name\":\"IDToken2\",\"value\":\"" +password+"\"}],\"_id\":1}]}";

		Response response = given().log().all()
				.queryParam("authIndexType", "service")
				.queryParam("authIndexValue", authIndexValue)
				.header("Content-Type", "application/json")
				.body(payload)
				.when().log().all()
				.post(ciamUrl + "json/realms/root/realms/"+realmType+"/authenticate")
				.then().log().all()
				.assertThat().statusCode(200).extract().response();

		authId = response.getBody().jsonPath().getString("authId");
		return authId;
	}
	
	public static String ciamLoginGeoLocation( String ciamUrl, String realmType,String authIndexValue)
			throws HttpStatusException {
		
		String payload = "{\"authId\":\""+authId+"\",\"callbacks\":[{\"type\":\"HiddenValueCallback\",\"output\":[{\"name\":\"value\",\"value\":\"\"},{\"name\":\"id\",\"value\":\"clientScriptOutputData\"}],\"input\":[{\"name\":\"IDToken2\",\"value\":\"{}\"}]}]}";

		Response response = given().log().all()
				.queryParam("authIndexType", "service")
				.queryParam("authIndexValue", authIndexValue)
				.header("Content-Type", "application/json")
				.body(payload)
				.when().log().all()
				.post(ciamUrl + "json/realms/root/realms/"+realmType+"/authenticate")
				.then().log().all()
				.assertThat().statusCode(200).extract().response();
		
		cookieslog = response.getDetailedCookies();
		JSONObject obj = new JSONObject(response.getBody().asString());		
		if(obj.has("authId")) {
			authId = obj.getString("authId");
		}	
		tokenId = obj.has("tokenId") ? obj.getString("tokenId") : null;
		return tokenId;
	}
	
	public static String ciamLoginChannelDisplay( String ciamUrl, String realmType,String authIndexValue)
			throws HttpStatusException {
		
		String payload = "{\"authId\":\""+authId+"\",\"callbacks\":[{\"type\":\"HiddenValueCallback\",\"output\":[{\"name\":\"value\",\"value\":\"\"},{\"name\":\"id\",\"value\":\"channelinformation\"}],\"input\":[{\"name\":\"IDToken2\",\"value\":\"output\"}]}]}";

		Response response = given().log().all()
				.queryParam("authIndexType", "service")
				.queryParam("authIndexValue", authIndexValue)
				.header("Content-Type", "application/json")
				.body(payload)
				.when().log().all()
				.post(ciamUrl + "json/realms/root/realms/"+realmType+"/authenticate")
				.then().log().all()
				.assertThat().statusCode(200).extract().response();

		authId = response.getBody().jsonPath().getString("authId");
		return authId;
		
	}
	
	public static String ciamLoginChannelSelect( String ciamUrl, String realmType,String authIndexValue)
			throws HttpStatusException {
		
		String payload = "{\"authId\":\""+authId+"\",\"callbacks\":[{\"type\":\"ChoiceCallback\",\"output\":[{\"name\":\"prompt\",\"value\":\"Select MFA Channel\"},{\"name\":\"choices\",\"value\":[\"Mobile\",\"Email\",\"Secondary Email\"]},{\"name\":\"defaultChoice\",\"value\":1}],\"input\":[{\"name\":\"IDToken1\",\"value\":1}]}]}";

		Response response = given().log().all()
				.queryParam("authIndexType", "service")
				.queryParam("authIndexValue", authIndexValue)
				.header("Content-Type", "application/json")
				.body(payload)
				.when().log().all()
				.post(ciamUrl + "json/realms/root/realms/"+realmType+"/authenticate")
				.then().log().all()
				.assertThat().statusCode(200).extract().response();

		authId = response.getBody().jsonPath().getString("authId");
		return authId;
	}
	
	public static String ciamLoginOTPRetrieve( String ciamUrl, String realmType,String authIndexValue)
			throws HttpStatusException {
		
		String payload = "{\"authId\":\""+authId+"\",\"callbacks\":[{\"type\":\"HiddenValueCallback\",\"output\":[{\"name\":\"value\",\"value\":\"\"},{\"name\":\"id\",\"value\":\"output\"}],\"input\":[{\"name\":\"IDToken2\",\"value\":\"output\"}]}]}";

		Response response = given().log().all()
				.queryParam("authIndexType", "service")
				.queryParam("authIndexValue", authIndexValue)
				.header("Content-Type", "application/json")
				.body(payload)
				.when().log().all()
				.post(ciamUrl + "json/realms/root/realms/"+realmType+"/authenticate")
				.then().log().all()
				.assertThat().statusCode(200).extract().response();

		authId = response.getBody().jsonPath().getString("authId");
		return authId;
	}
	
	public static String ciamLoginOTPHidden( String ciamUrl, String realmType,String authIndexValue)
			throws HttpStatusException {
		
		String payload = "{\"authId\":\""+authId+"\",\"callbacks\":[{\"type\":\"HiddenValueCallback\",\"output\":[{\"name\":\"value\",\"value\":\"\"},{\"name\":\"id\",\"value\":\"otpToAutomaticTestAccount\"}],\"input\":[{\"name\":\"IDToken2\",\"value\":\"otpToAutomaticTestAccount\"}]}]}";

		Response response = given().log().all()
				.queryParam("authIndexType", "service")
				.queryParam("authIndexValue", authIndexValue)
				.header("Content-Type", "application/json")
				.body(payload)
				.when().log().all()
				.post(ciamUrl + "json/realms/root/realms/" + realmType + "/authenticate")
				.then().log().all()
				.assertThat().statusCode(200).extract().response();

		authId = response.getBody().jsonPath().getString("authId");
		return authId;
	}
	
	public static String ciamLoginOTPResponse( String ciamUrl, String realmType,String authIndexValue,String otpCode)
			throws HttpStatusException {
		
		String payload = "{\"authId\":\""+authId+"\",\"callbacks\":[{\"type\":\"PasswordCallback\",\"output\":[{\"name\":\"prompt\",\"value\":\"One Time Password\"}],\"input\":[{\"name\":\"IDToken1\",\"value\":\""+otpCode+"\"}]}]}";

		Response response = given().log().all()
				.queryParam("authIndexType", "service")
				.queryParam("authIndexValue", authIndexValue)
				.header("Content-Type", "application/json")
				.body(payload)
				.when().log().all()
				.post(ciamUrl + "json/realms/root/realms/"+realmType+"/authenticate")
				.then().log().all()
				.assertThat().statusCode(200).extract().response();
		
		cookieslog = response.getDetailedCookies();
		tokenId =  response.getBody().jsonPath().getString("tokenId");
		return tokenId;
	}
	
	public static String ciamLoginAuthorize(String ciamUrl,String clientId, String redirectUri)
			throws HttpStatusException {
		
		Response response = given().log().all().urlEncodingEnabled(false)
				.queryParam("response_type", "code")
				.queryParam("client_id", clientId)
				.queryParam("redirect_uri",redirectUri)
				.queryParam("state", "some-state")
				.queryParam("nonce", "some-nonce")
				.queryParam("csrf", tokenId)
				.queryParam("scope", "openid%20ciam")
				.cookies(cookieslog)
				.redirects().follow(false)
				.when().log().all()
				.get(ciamUrl + "oauth2/authorize")
				.then().log().all().assertThat().statusCode(302).extract().response();
		
		String location = response.getHeader("Location");
		code = location.split("=")[1].split("&")[0];
		return code;
	}
	
	public static String ciamLoginFetchOIDCToken(String ciamUrl,String clientId, String clientSecret,String redirectUri)
			throws HttpStatusException {
		
		Map<String, String> planBody = new HashMap<>();
		planBody.put("grant_type", "authorization_code");
		planBody.put("code", code);
		planBody.put("client_id", clientId);
		planBody.put("client_secret", clientSecret);
		planBody.put("redirect_uri", redirectUri);

	    Response response = given().log().all()
				.formParams(planBody)
				.cookies(cookieslog)
				.when().log().all()
				.post(ciamUrl + "oauth2/access_token")
				.then().log().all().assertThat().statusCode(200).extract().response();
	    
	    return response.jsonPath().getString("access_token");
	}
	
	
	/***************************************Get Ciam User Info Response*******************************************************/
	public static ArrayList<String> ciamLoginFetchUserInfo(String ciamUrl, String oidcAccessToken) throws Exception {
		ArrayList<String> userInfo = new ArrayList<String>();
		Response response =	given().log().all()
				.contentType("application/json")
				.headers("Authorization", "Bearer " + oidcAccessToken)
				.cookies(cookieslog)
				.when().log().all()
				.get(ciamUrl +"oauth2/userinfo")
				.then().log().all().assertThat().statusCode(200).extract().response();
         
		userInfo.add(response.jsonPath().getString("ciamSessionRef"));
		userInfo.add(response.jsonPath().getString("ciam_id"));
		return userInfo;
	}
	
	
	/***************************************ciam apigee token*******************************************************/
	public static String getApigeeTokenCIAM() {
		
		String requestApiPath = BaseTest.getValue("url_apigee_auth_host");
		
		Map<String, String> planBody = new HashMap<>();
		planBody.put("client_id", BaseTest.getValue("ciam_apigee_client_id"));
		planBody.put("client_secret", BaseTest.getValue("ciam_apigee_client_secret"));
		planBody.put("grant_type", BaseTest.getValue("ciam_apigee_grant_type"));
		planBody.put("scope", BaseTest.getValue("ciam_apigee_scope"));

		Response apigeeTokenResponse = given().log().all()
				.contentType("application/json")
				.body(planBody)
				.when().log().all()
				.post(requestApiPath)
				.then().log().all().assertThat().statusCode(200).extract().response();
		
		ExtentManager.reportlog(LogStatus.INFO, " CIAM Apigee Token endpoint :" + requestApiPath, true);
		return apigeeTokenResponse.jsonPath().getString("access_token");
	}
	
	/***************************************grs apigee token*******************************************************/
	public static String getApigeeTokenGRS() {
		
		String requestApiPath = BaseTest.getValue("url_apigee_auth_host");
		
		Map<String, String> planBody = new HashMap<>();
		planBody.put("client_id", BaseTest.getValue("grs_apigee_client_id"));
		planBody.put("client_secret", BaseTest.getValue("grs_apigee_client_secret"));
		planBody.put("grant_type", BaseTest.getValue("grs_apigee_grant_type"));
		planBody.put("scopes", BaseTest.getValue("grs_apigee_scope"));

		Response apigeeTokenResponse = given().log().all()
				.contentType("application/json")
				.body(planBody)
				.when().log().all()
				.post(requestApiPath)
				.then().log().all().assertThat().statusCode(200).extract().response();
		 
		
		 ExtentManager.reportlog(LogStatus.INFO, " GRS Apigee Token Endpoint :" + requestApiPath, true);
		 return apigeeTokenResponse.jsonPath().getString("access_token");
	}
	
	/***************************************ciam restricted apigee token*******************************************************/
	public static String getApigeeTokenRestrictedScope() {
		
		String requestApiPath = BaseTest.getValue("url_apigee_auth_host");
		
		Map<String, String> planBody = new HashMap<>();
		planBody.put("client_id", BaseTest.getValue("ciam_apigee_client_id"));
		planBody.put("client_secret", BaseTest.getValue("ciam_apigee_client_secret"));
		planBody.put("grant_type", BaseTest.getValue("ciam_apigee_grant_type"));
		planBody.put("scope", BaseTest.getValue("ciam_apigee_Restricted_scope"));

		Response apigeeTokenResponse = given().log().all()
				.contentType("application/json")
				.body(planBody)
				.when().log().all()
				.post(requestApiPath)
				.then().log().all().assertThat().statusCode(200).extract().response();
		
		ExtentManager.reportlog(LogStatus.INFO, " CIAM Apigee Token endpoint :" + requestApiPath, true);
		return apigeeTokenResponse.jsonPath().getString("access_token");
	}	
	
	/***************************************SLX - Get ciam access token response*******************************************************/
	public static Response getCiamAccessTokenResponse( String ciamId,String ciamSessionRef,String oidcAccessToken,String ciamApigeeToken,String language,String identifier, String APIVersion) throws HttpStatusException {
		
		String requestApiPath = BaseTest.getValue("url_apigee_api_host") + BaseTest.getValue("base_path1")+BaseTest.getValue("ciamAccessTokenApiPath");

		JSONObject inputBody = new JSONObject();
	    inputBody.put("ciam_id", ciamId);
	    inputBody.put("identifier", identifier);
	    inputBody.put("language", language);
	    inputBody.put("oidc_token", oidcAccessToken);
	    inputBody.put("ciam_session", ciamSessionRef);
		String inputBodyString=inputBody.toString();

		Response response = given().log().all()
				.header("Content-Type","application/json")
				.header("Authorization", "Bearer " + ciamApigeeToken)
				.header("API-VERSION", APIVersion)
				.body(inputBodyString)
				.when().log().all()
				.post(requestApiPath)
				.then().log().all().assertThat().extract().response();
		
		ExtentManager.reportlog(LogStatus.INFO, "ciam/access/token Endpoint :" + requestApiPath, true);
		ExtentManager.reportlog(LogStatus.INFO, "Request is :" + inputBody.toString(), true);
		ExtentManager.reportlog(LogStatus.INFO, "Response is :" + response.asString(), true);
		ExtentManager.reportlog(LogStatus.INFO, "Response Status Code is : " + response.getStatusCode(), true);
		
		return response;
	}
	
	/***************************************MPS- Get ciam access token response*******************************************************/
	public static Response getCiamAccessTokenResponse(String ciamId,String ciamSessionRef,String oidcAccessToken,String ciamApigeeToken,String language,String identifier,String APIVersion, String realm) throws HttpStatusException {
		
		String requestApiPath = BaseTest.getValue("url_apigee_api_host") + BaseTest.getValue("base_path1")+BaseTest.getValue("ciamAccessTokenApiPath");
//		String id = identifier.split(",")[0];
//		String isFullRegValue = identifier.split(",")[1];

		JSONObject inputBody = new JSONObject();
	    inputBody.put("ciam_id", ciamId);
	    inputBody.put("identifier", identifier);
	    inputBody.put("language", language);
	    inputBody.put("oidc_token", oidcAccessToken);
	    inputBody.put("ciam_session", ciamSessionRef);
		String inputBodyString=inputBody.toString();
		
		Response response = given().log().all()
				.header("Content-Type","application/json")
				.header("Authorization", "Bearer " + ciamApigeeToken)
				.header("API-VERSION", APIVersion)
				//.header("isFullReg", isFullRegValue)
				.header("realm", realm)
				.body(inputBodyString)
				.when().log().all()
				.post(requestApiPath)
				.then().log().all().assertThat().extract().response();
		
		ExtentManager.reportlog(LogStatus.INFO, "ciam/access/token end point :" + requestApiPath, true);
		ExtentManager.reportlog(LogStatus.INFO, "Request is :" + inputBody.toString(), true);
		ExtentManager.reportlog(LogStatus.INFO, "Response is :" + response.asString(), true);
		ExtentManager.reportlog(LogStatus.INFO, "Response Status Code is : " + response.getStatusCode(), true);
		
		return response;
	}
	

	/***************************************Identity token response*******************************************************/
	public static Response getIdentityTokenResponse(String ciamApigeeToken,String LegacySys,String sessionTimeout,String refreshTimeout,String custId,String ciamNonceUuid) throws HttpStatusException {
		
		String requestApiPath = BaseTest.getValue("url_apigee_api_host") + BaseTest.getValue("base_path1")+BaseTest.getValue("identityTokenApiPath");		
		JSONObject innerJson = new JSONObject();
		JSONObject inputBody = new JSONObject();
		
		if(LegacySys.equals("SLX")) {
			innerJson.put("partic_id", custId);
		}else {
			innerJson.put("indCustId", custId);
		}
		innerJson.put("ciamNonceUuid", ciamNonceUuid);
			    
	    inputBody.put("legacy_system_id", LegacySys);
	    inputBody.put("session_timeout", sessionTimeout);
	    inputBody.put("refresh_timeout", refreshTimeout);
	    inputBody.put("legacy_keys", innerJson);
		String inputBodyString=inputBody.toString();

		Response response = given().log().all()
				.header("Content-Type","application/json")
				.header("Authorization", "Bearer " + ciamApigeeToken)
				.body(inputBodyString)
				.when().log().all()
				.post(requestApiPath)
				.then().log().all().assertThat().extract().response();
		
		ExtentManager.reportlog(LogStatus.INFO, "identity/token Endpoint :" + requestApiPath, true);
		ExtentManager.reportlog(LogStatus.INFO, "Request is :" + inputBody.toString(), true);
		ExtentManager.reportlog(LogStatus.INFO, "Response is :" + response.asString(), true);
		ExtentManager.reportlog(LogStatus.INFO, "Response Status Code is : " + response.getStatusCode(), true);
		
		return response;
	}
	
	/***************************************search mapping*******************************************************/
	public static Response getSearchMappingResponse(String provider, String id,String source, String accessTokenAPIGEE) throws HttpStatusException {
		
		String requestApiPath = BaseTest.getValue("url_apigee_api_host") + BaseTest.getValue("base_path2")+BaseTest.getValue("searchMappingApiPath");

		JSONObject inputBody = new JSONObject();
	    inputBody.put("provider", provider);
	    inputBody.put("id", id);
	    inputBody.put("source", source);
	    inputBody.put("status", "active");
		String inputBodyString=inputBody.toString();
		
		Response response = given().log().all()
				.header("Content-Type","application/json")
				.header("Authorization", "Bearer " + accessTokenAPIGEE)
				.body(inputBodyString)
				.when().log().all()
				.post(requestApiPath)
				.then().log().all().assertThat().extract().response();
		
		ExtentManager.reportlog(LogStatus.INFO, "Request is :" + inputBody.toString(), true);
		ExtentManager.reportlog(LogStatus.INFO, "Response is :" + response.asString(), true);
		ExtentManager.reportlog(LogStatus.INFO, "Response Status Code is : " + response.getStatusCode(), true);
		
		return response;
	}

/***************************************Update Existing Mapping*******************************************************/
	public static Response updateExistingMapping(String mappingID, String idALabel, String idBLabel,String accessTokenAPIGEE)
			throws HttpStatusException {
        String payload = "{\"status\":\"inactive\",\"idA\":{\"label\":\"" + idALabel +"\"},\"idB\":{\"label\":\"" + idBLabel+"\"},\"metadata\":{\"userId\":\"zhuxi\",\"userDomain\":\"QA\",\"comment\":\"test1\"}}";
		String requestApiPath = BaseTest.getValue("url_apigee_api_host") + BaseTest.getValue("base_path2");

		Response response = given().log().all()
				.header("Content-Type", "application/json")
				.header("Authorization", "Bearer " + accessTokenAPIGEE)
				.body(payload)
				.when().log().all()
				.post(requestApiPath +"/mappings/"+ mappingID)
				.then().log().all().assertThat().extract().response();

		ExtentManager.reportlog(LogStatus.INFO, "Request is :" + payload, true);
		ExtentManager.reportlog(LogStatus.INFO, "Response is :" + response.asString(), true);
		ExtentManager.reportlog(LogStatus.INFO, "Response Status Code is : " + response.getStatusCode(), true);

		return response;
	}
	
	/***************************************Create Mapping*******************************************************/
	public static Response createMapping(String idAProvider, String idASource,String customerID, String idALabel,String idBProvider, String idBSource, String ciamID,String idBLabel,String accessTokenAPIGEE)
			throws HttpStatusException {
        String payload = "{\"status\":\"ACTIVE\",\"owner\":\"grs\",\"idA\":{\"provider\":\""+idAProvider+"\",\"source\":\""+idASource+"\",\"id\":\""+customerID+"\",\"label\":\""+idALabel+"\"},\"idB\":{\"provider\":\""+idBProvider+"\",\"source\":\""+idBSource+"\",\"id\":\""+ciamID+"\",\"label\":\""+idBLabel+"\"},\"metadata\":{\"userId\":\"nisar92ankit\",\"userDomain\":\"grs\",\"comment\":\"New Mapping\"}}";
		String requestApiPath = BaseTest.getValue("url_apigee_api_host") + BaseTest.getValue("base_path2");
		
		Response response = given().log().all()
				.header("Content-Type", "application/json")
				.header("Authorization", "Bearer " + accessTokenAPIGEE)
				.body(payload)
				.when().log().all()
				.post(requestApiPath +"/mappings")
				.then().log().all().assertThat().extract().response();

		ExtentManager.reportlog(LogStatus.INFO, "Request is :" + payload, true);
		ExtentManager.reportlog(LogStatus.INFO, "Response is :" + response.asString(), true);
		ExtentManager.reportlog(LogStatus.INFO, "Response Status Code is : " + response.getStatusCode(), true);

		return response;
	}
	
	/***************************************SLX - User Info*******************************************************/
	
	public static Response getUserInfoResponse(String ciamId, String oidcAccessToken,
			String ciamApigeeToken, String language, String identifier, String APIVersion) throws HttpStatusException {

		String requestApiPath = BaseTest.getValue("url_apigee_api_host") + BaseTest.getValue("base_path1") + BaseTest.getValue("userInfoApiPath");

		JSONObject inputBody = new JSONObject();
		inputBody.put("ciam_id", ciamId);
		inputBody.put("identifier", identifier);
		inputBody.put("language", language);
		inputBody.put("oidc_token", oidcAccessToken);
		String inputBodyString = inputBody.toString();

		Response response = given().log().all().header("Content-Type", "application/json")
				.header("Authorization", "Bearer " + ciamApigeeToken).header("API-VERSION", APIVersion)
				.body(inputBodyString)
				.when().log().all()
				.post(requestApiPath)
				.then().log().all()
				.assertThat().extract().response();

		ExtentManager.reportlog(LogStatus.INFO, "user/info Endpoint :" + requestApiPath, true);
		ExtentManager.reportlog(LogStatus.INFO, "Request is :" + inputBody.toString(), true);
		ExtentManager.reportlog(LogStatus.INFO, "Response is :" + response.asString(), true);
		ExtentManager.reportlog(LogStatus.INFO, "Response Status Code is : " + response.getStatusCode(), true);

		return response;
	}
}







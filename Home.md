# Introduction
IDmission is software that eliminates risk associated with false identities by combining security compliance standards with passive liveness detection. The IDmission product suite is delivered as a mobile and cloud solution, or as technology components for advanced developers.

## Document use
This document introduces APIs within the IDmission product suite that support Identity Proofing. Developers and QA testers should reference this document for information on setup, configuration and use of IDmission Identity APIs. 

Details about documented enhancements and additional updates are available in the Document Version History section. IDmission recommends reading this entire document as a guide to fully understand our API functionality and its respective capabilities. 

## Additional support
For additional support with IDmission Identity APIs, please contact our Customer Support Team at support@idmission.com or submit a service request via the [My eVolv Portal](https://demo.idmission.com/eVolv/).

## Overview
IDmission web APIs allow you to validate identities in order to prevent liability and fraud. In addition, you can create an integration level user account that grants you access to these APIs, as well as our IDmission Sandbox environment for testing.

# General API Guidelines and Examples
The XML messages carry the following conventions:
* RQ suffix used for requests (e.g. `ThirdPartyFormSearchRQ`)
* RS suffix used for responses (e.g. `ThirdPartyFormSearchRS`)

To understand the responses, use Status/Status_Code and Status/Status_Message (to obtain the status of execution) as follows:

`ThirdPartyFormSearchRS/Status/Status_Code`
`ThirdPartyFormSearchRS/Status/Status_Message`

## Example: Java
To submit a request in Java, use the following:  

  public String submitRequest(String url, String requestXml) {
    String exceptionCode = "";
    String exceptionStatusMsg = "";
    String resp = "";
    SSLContext sslContext = null;
    HttpURLConnection httpConn = null;
    
    try {
      URL urlObj = new URL(url);
      URLConnection conn = urlObj.openConnection();
      httpConn = (HttpURLConnection) conn;
      httpConn.setRequestMethod("POST");

      int readTimeout = 15 * 1000;
      int connTimeout = 1000;
      logger.info(" ReadTimeout >>" + readTimeout + "<< connTimeout >> " + connTimeout);
      httpConn.setConnectTimeout(connTimeout);
      httpConn.setReadTimeout(readTimeout);
      httpConn.setDoInput(true);
      logger.info(" Host url >>" + url);
      httpConn.setDoOutput(true);
      OutputStream outStream = httpConn.getOutputStream();
      outStream.write(requestXml.getBytes());
      outStream.close();
      InputStream inStream = httpConn.getInputStream();
      ByteArrayOutputStream respBytes = new ByteArrayOutputStream();
      transfer(inStream, respBytes, false, 1024);
      resp = new String(respBytes.toByteArray());
    } catch (Exception e) {
      logger.error("Error while using processing", respe);
    }
 `   return resp;`
  `}`

**Note**: Before using the preceding code, please verify that TLS1.2 support is already added to the JVM ( -Dhttps.protocols=TLSv1, TLSv1.1, TLSv1.2).



## Example: Python 3
To submit a request in Python 3, use the following:  

import urllib.request
import ssl
ctx = ssl.SSLContext(ssl.PROTOCOL_TLSv1_2)
requestString = "Your Request"
url = 'Your URL'
f = urllib.request.urlopen(url, data = bytes(requestString, 'utf-8'), context = ctx)
resp = f.read().decode('utf-8')
print("" + resp)

## Example: C# / .NET

To submit a request in C# / .NET, use the following:  

	public static String postRequest(String url, String requestXML) 
	{
		String resp = null;
		HttpWebRequest request = (HttpWebRequest)WebRequest.Create(url);
		byte[] requestBytes = System.Text.Encoding.UTF8.GetBytes(requestXML);
		request.ContentType = "text/xml; encoding='utf-8'";
		request.ContentLength = requestBytes.Length;
		request.Method = "POST";
		Stream requestStream = request.GetRequestStream();
		requestStream.Write(requestBytes, 0, requestBytes.Length);
		requestStream.Close();
		HttpWebResponse response = (HttpWebResponse)request.GetResponse();;
		if (response.StatusCode == HttpStatusCode.OK)
		{
			Stream responseStream = response.GetResponseStream();
			string responseStr = new StreamReader(responseStream).ReadToEnd();
			return responseStr;
		}
		return resp;
	}

## Certification URL for API:
To submit the application, use the following link:
[https://evolv.idmission.com/IDS/service/integ/idm/thirdparty/upsert](https://evolv.idmission.com/IDS/service/integ/idm/thirdparty/upsert)

**Note**: Follow the examples in the subsequent sections to as guide to XML formatting for testing.
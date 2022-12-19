# Overview
The purpose of this document is to describe the technical interface of the API (Application Programming Interface) and its minimum data requirements. This document serves as the guide to integrate your site with Overflow.
Overflow offers two ways for you to integrate:
1. via SOAP
1. via REST

## SOAP
You can integrate using the SOAP (Simple Object Access Protocol) interface over HTTP. SOAP allows the API to make a strong definition of the required input and output for its different operations. This definition is described in a WSDL (Web Services Description Language) document.
For more information about SOAP and WSDL, please refer to W3C (World Wide Web Consortium) documentation, https://www.w3.org/TR/soap.

SOAP Endpoints:
* https://test.overflowhub.com.au/PingTreeService.svc
* https://overflowhub.com.au/PingTreeService.svc

WSDL:
* https://test.overflowhub.com.au/PingTreeService.svc?wsdl
* https://overflowhub.com.au/PingTreeService.svc?wsdl

The required elements, element order, and data fields as described in the WSDL are explained in the XSD.

XSD: https://overflowhub.com.au/PingTreeService.svc?xsd=xsd2

## REST
You can integrate using REST (REpresentational State Transfer) over HTTP. REST is a software architectural style that defines a set of constraints to be used for creating web services. Web services that conform to the REST architectural style, termed RESTful web services, provide interoperability between computer systems on the Internet. RESTful web services allow the requesting systems to access and manipulate textual representations of web resources by using a uniform and predefined set of stateless operations.

REST Endpoints:
* https://test.overflowhub.com.au//api/v1/sell
* https://overflowhub.com.au/api/v1/sell

# Authentication
Before the affiliates can communicate to our API, they must secure the username 
and password, which will be required in submitting customer loan data.
## SOAP
Our SOAP API uses [WS-Security](https://en.wikipedia.org/wiki/WS-Security).
```
<soapenv:Envelope xmlns:mar="http://schemas.datacontract.org/2004/07/MarketOverflow.Soap.Contracts.DataContracts" xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:tem="http://tempuri.org/">
   <soapenv:Header>
      <wsse:Security soapenv:mustUnderstand="1" xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:wsu="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
         <wsse:UsernameToken>
            <wsse:Username>DummyJourney</wsse:Username>
            <wsse:Password>DummyJourney</wsse:Password>
         </wsse:UsernameToken>
      </wsse:Security>
   </soapenv:Header>  
</soapenv:Envelope>

```
## REST
Our REST API uses [Basic Authentication](https://swagger.io/docs/specification/authentication/basic-authentication/).

You must encode your given username and password joined by a single colon using [base64](https://en.wikipedia.org/wiki/Base64).

You can try encoding sample credentials [here](https://www.base64encode.org).

This value must be supplied in the request header **Authorization: Basic <base64_encoded_credentials>**.

**Example Credentials**: Username: **DummyJourney**  Password: **DummyJourney**

**Request Header**: Authorization: **Basic RHVtbXlKb3VybmV5OkR1bW15Sm91cm5leQ==**

In addition, the API is only accessible via [HTTPS](https://en.wikipedia.org/wiki/HTTPS).

## Authentication Error
If your username or password is incorrect you will received the following response

### SOAP
```
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <s:Fault>
         <faultcode xmlns:a="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd">a:InvalidSecurity</faultcode>
         <faultstring xml:lang="en-US">An error occurred when verifying security for the message.</faultstring>
      </s:Fault>
   </s:Body>
</s:Envelope>

```
### REST
You will receive a response code of **401**.

# Submitting the Customer Data as Request Parameter
Collect the information needed for the loan application from your site, which will be filled as 
parameters to the SOAP message/envelope Or REST parameter.  

## Request Parameter
The request takes the following parameters:

<table>
  <tr>
   <td>Parameter
   </td>
   <td>Data Type
   </td>
   <td>Required
   </td>
   <td>Description
   </td>
  </tr>

  <tr>
   <td>ReferenceId
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>Affiliate Unique Lead Id
   </td>
  </tr>
  <tr>
   <td>Title
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>The title of customer. Valid values are:

    Mr
    Ms
    Mrs
    Miss
   </td>
  </tr>

  <tr>
   <td>FirstName
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The first name of the customer.
   </td>
  </tr>
  <tr>
   <td>LastName
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The last name of the customer.
   </td>
  </tr>
    <tr>
   <td>Email

   </td>
   <td>string

   </td>
   <td>Required

   </td>
   <td>The primary email of the customer.

   </td>
  </tr>
   <tr>
   <td>MobileNumber

   </td>
   <td>string

   </td>
   <td>Required

   </td>
   <td>The mobile of the customer.

   </td>
  </tr>
    <tr>
   <td>LandlineNumber

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The landline or home phone of the customer.

   </td>
  </tr>
  <tr>
   <td>DateOfBirth
   </td>
   <td>datetime
   </td>
   <td>Required
   </td>
   <td>The date of birth of customer.

Format required YYYY-MM-DD

e.g. 1976-10-20
   </td>
  </tr>
  <tr>
   <td>DriversLicense
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>The driver's license of the customer.
   </td>
  </tr>
<tr>
   <td colspan="4" >Address
   </td>
  </tr>
  <tr>
   <td>UnitNumber
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>The address' unit number of the customer.
   </td>
  </tr>
  <tr>
   <td>StreetNumber
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address' street number of the customer.
   </td>
  </tr>
  <tr>
   <td>Street
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address' street name of the customer.
   </td>
  </tr>
  <tr>
   <td>City
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address' city or suburb of the customer.
   </td>
  </tr>
    <tr>
   <td>StateCode
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address state code of the customer:

        QLD
        NSW
        SA
        TAS
        VIC
        WA
        NT
        ACT
   </td>
  </tr>
  <tr>
   <td>PostCode
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address postcode of the customer.
   </td>
  </tr>
  <tr>
   <td>MoveInDate
   </td>
   <td>datetime
   </td>
   <td>Optional
   </td>
   <td>The date from which the customer has resided at the address.  
Format required  YYYY-MM-DD.

e.g. 1976-10-20
   </td>
  </tr>
  
  <tr>
   <td>ResidentialStatus
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The residential status of the customer. Valid values are:

        Rent
        Own
        Living with friends / family
   </td>
  </tr>
<tr>
   <td colspan="4" >EmploymentDetails
   </td>
  </tr>
  <tr>
   <td>EmploymentStatus
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The employment status of the customer. Valid values are

        Full time
        Part time
        Self-employed
        Centrelink
        Unemployed
        Casual
   </td>
  </tr>
  <tr>
   <td>Duration

   </td>
   <td>string

   </td>
   <td>Required

   </td>
   <td>The employment tenure of the customer.

Valid values are

Less than 3 months
3 months to 1 year
More than 1 year
   </td>
  </tr>
  <tr>
   <td>EmployerName

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The name of customer’s employer.

   </td>
  </tr>
  <tr>
   <td>JobTitle

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The job title or position of the customer.

   </td>
  </tr>
  <tr>
   <td>NetPay

   </td>
   <td>double

   </td>
   <td>Optional

   </td>
   <td>The net monthly pay of customer.  
No currency symbols or comma separations. Format: 1000.00

   </td>
  </tr>
  <tr>
   <td>PayFrequency

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The pay frequency of customer. Valid values are

    Weekly
    Fortnightly
    Monthly


   </td>
  </tr>
 
   <tr>
   <td>NextPayDate

   </td>
   <td>datetime

   </td>
   <td>Optional

   </td>
   <td>The next pay date of the customer. 
Format required YYYY-MM-DD.

e.g. 2018-06-20

   </td>
  </tr>
  <tr>
   <td>LoanAmount
   </td>
   <td>double
   </td>
   <td>Required
   </td>
   <td>The requested loan amount of customer. No currency symbols or comma separations.  
Format: 1000.00
   </td>
  </tr>
  <tr>
   <td>LoanPurpose
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The purpose of the loan of the customer.  
Valid values are:

        Business expenses
        Car Maintenance / Rego
        Repaying Existing Debt
        Child / Dependent Related Expenses
        Education & Training
        Entertainment / Leisure / Gifts
        Home Improvements/Goods /Furniture
        Luxury Purchase
        Medical / Dental
        Mortgage / Rent / Bond
        Personal Care
        Travel / Holiday
        Utilities        
   </td>
  </tr>
  <tr>
   <td>Bankstatement
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>The customer Bank Statement in JSON string format. Required if using immediate response.
   </td>
  </tr>
<tr>
   <td colspan="4" >CustomValues (more than 1 is allowed)
   </td>
  </tr>
   <tr>
   <td>Name
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>The name of the additional value regarding the customer
   </td>
  </tr>
   <tr>
   <td>Value
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td> The value of the additional value regarding the customer
   </td>
  </tr>
  <tr>
   <td>SecuredLoans
   </td>
   <td>bool
   </td>
   <td>Optional
   </td>
   <td>This is a Boolean field to determine if the loan is secured.  true/false
   </td>
  </tr>
  
  <tr>
   <td>MarketingConsent
   </td>
   <td>bool
   </td>
   <td>Optional
   </td>
   <td>This is a Boolean field to determine if the customer allows Overflow to send out marketing email/SMS.  true/false
   </td>
  </tr>
  
  <tr>
   <td>AutoEmail
   </td>
   <td>bool
   </td>
   <td>Optional
   </td>
   <td>This is a Boolean field to determine if an email notification will be sent to the customer about this application.  true/false
   </td>
  </tr>
  
   <tr>
   <td>AutoSMS
   </td>
   <td>bool
   </td>
   <td>Optional
   </td>
   <td>This is a Boolean field to determine if an SMS notification will be sent to the customer about this application.  true/false
   </td>
  </tr>
    
<tr>
   <td>TermsAgreed
   </td>
   <td>bool
   </td>
   <td>Required (if Immediate Response this must be True)
   </td>
   <td>This is a Boolean field to determine if the customer has agreed to the terms and conditions.  true/false
   </td>
  </tr>
  
  <tr>
   <td>AcceptAntiHawking
   </td>
   <td>bool
   </td>
   <td>Required (if Immediate Response this must be True)
   </td>
   <td>This is a Boolean field to determine if the lead accepts the anti-hawking conditions.  true/false
   </td>
  </tr>

</table>


# Example Request
## SOAP
The following is an example loan application request using SOAP:
```
<soapenv:Envelope xmlns:mar="http://schemas.datacontract.org/2004/07/MarketOverflow.Soap.Contracts.DataContracts" xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:tem="http://tempuri.org/">
   <soapenv:Header>
      <wsse:Security soapenv:mustUnderstand="1" xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:wsu="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
         <wsse:UsernameToken>
            <wsse:Username>DummyJourney</wsse:Username>
            <wsse:Password>DummyJourney</wsse:Password>
         </wsse:UsernameToken>
      </wsse:Security>
   </soapenv:Header>
   <soapenv:Body>
      <tem:Sell>
         <tem:lead>
            <!--Optional:-->
            <mar:ReferenceId>1</mar:ReferenceId>
            <!--Optional:-->
            <mar:Title>Mr.</mar:Title>
            <mar:FirstName>Layton</mar:FirstName>
            <mar:LastName>Brookss</mar:LastName>
            <mar:Email>layton@mail.com</mar:Email>
            <mar:MobileNumber>0412345677</mar:MobileNumber>
            <!--Optional:-->
            <mar:LandlineNumber>12345679</mar:LandlineNumber>
            <mar:DateOfBirth>1988-04-15</mar:DateOfBirth>
            <!--Optional:-->
            <mar:DriversLicense>123abc123</mar:DriversLicense>
            <mar:Address>
               <!--Optional:-->
               <mar:UnitNumber>1A</mar:UnitNumber>
               <mar:StreetNumber>14</mar:StreetNumber>
               <mar:Street>Red Alley</mar:Street>
               <mar:City>Brisbane</mar:City>
               <mar:StateCode>NSW</mar:StateCode>
               <mar:PostCode>12345</mar:PostCode>
               <mar:ResidentialStatus>Living with friends/family</mar:ResidentialStatus>
               <!--Optional:-->
               <mar:MoveInDate>2018-07-15</mar:MoveInDate>
            </mar:Address>
            <mar:EmploymentDetails>
               <mar:EmploymentStatus>Casual</mar:EmploymentStatus>
               <mar:Duration>More than 1 year</mar:Duration>
               <!--Optional:-->
               <mar:EmployerName>Overflow</mar:EmployerName>
               <!--Optional:-->
               <mar:JobTitle>IT</mar:JobTitle>
               <!--Optional:-->
               <mar:NetPay>150</mar:NetPay>
               <!--Optional:-->
               <mar:PayFrequency>Monthly</mar:PayFrequency>              
            </mar:EmploymentDetails>
            <mar:LoanAmount>1000</mar:LoanAmount>
            <mar:LoanPurpose>Business Expenses</mar:LoanPurpose>
            <!--Optional:-->
            <mar:Bankstatement/>
            <!--Optional:-->
            <mar:CustomValues>
               <mar:CustomValue>
                  <mar:Name>CredfinApplicationId</mar:Name>
                  <mar:Value>1111111</mar:Value>
               </mar:CustomValue>
            </mar:CustomValues>
            <mar:SecuredLoans>false</mar:SecuredLoans>
            <!--Optional:-->
            <mar:MarketingConsent>true</mar:MarketingConsent>
            <!--Optional:-->
            <mar:AutoEmail>true</mar:AutoEmail>
            <!--Optional:-->
            <mar:AutoSMS>true</mar:AutoSMS>
            <!--Optional:-->
            <mar:TermsAgreed>true</mar:TermsAgreed>
		    <!--Optional:-->
            <mar:AcceptAntiHawking>true</mar:AcceptAntiHawking>
         </tem:lead>
      </tem:Sell>
   </soapenv:Body>
</soapenv:Envelope>

```

## REST
The following is an example loan application request using REST:
```
{
  "ReferenceId": "1234",
  "Title": "Mr.",
  "FirstName": "Layton",
  "LastName": "Brookes",
  "Email": "layton@brooks.com",
  "MobileNumber": "0412345677",
  "LandlineNumber": "0412345677",
  "DateOfBirth": "1988-04-15",
  "DriversLicense": "",
  "Address": {
    "UnitNumber": "1",
    "StreetNumber": "1",
    "Street": "Street",
    "City": "City",
    "StateCode": "NSW",
    "PostCode": "1234",
    "ResidentialStatus": "Living with friends/family",
    "MoveInDate": "1988-04-15"
  },
  "EmploymentDetails": {
    "EmploymentStatus": "Casual",
    "Duration": "More than 1 year",
    "EmployerName": "Overflow",
    "JobTitle": "IT",
    "NetPay": 1000,
    "PayFrequency": "Monthly"
  },
  "LoanAmount": 1000,
  "LoanPurpose": "Business expenses",
  "Bankstatement": null,
  "CustomValues": [
    {
      "Name": "CredfinApplicationId",
      "Value": "11111"
    }
  ],
  "SecuredLoans": true,
  "MarketingConsent": true,
  "AutoEmail": true,
  "AutoSMS": true,
  "TermsAgreed": true,
  "AcceptAntiHawking": true
}

```
# Understanding the response
Our API will return a response message indicating if the application was accepted or denied.

## Fields
<table>
  <tr>
   <td><strong>Parameter</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>IsSold
   </td>
   <td>Indicates the request status, expected values are: 


True – if the request is a success (If Immediate Response the lead is sold to a lender).

False – if failed request (If Immediate Response the lead is not sold to a lender).
   </td>
  </tr>
  <tr>
   <td>RedirectUrl
   </td>
   <td>This will return a URL to which the customer must be redirected in order to complete the application. 
   </td>
  </tr>
  <tr>
   <td>Commission
   </td>
   <td>If Immediate Response will return the expected commission for the customer
   </td>
  </tr>
<tr>
  <tr>
   <td colspan="2" >Errors
   </td>
  </tr>
  <tr>
   <td>Code
   </td>
   <td>Code for any errors or validation issues encountered
   </td>
  </tr>
 <tr>
   <td>Message
   </td>
   <td>Message for any errors or validation issues encountered
   </td>
  </tr>
</table>

# Example Successful Response
## SOAP
The following is an example of a SOAP response message:
```
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" xmlns:u="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
   <s:Header>
      <o:Security s:mustUnderstand="1" xmlns:o="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd">
         <u:Timestamp u:Id="_0">
            <u:Created>2022-09-12T13:15:03.339Z</u:Created>
            <u:Expires>2022-09-12T13:20:03.339Z</u:Expires>
         </u:Timestamp>
      </o:Security>
   </s:Header>
   <s:Body>
      <SellResponse xmlns="http://tempuri.org/">
         <SellResult xmlns:a="http://schemas.datacontract.org/2004/07/MarketOverflow.Soap.Contracts.DataContracts" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:IsSold>true</a:IsSold>
            <a:RedirectUrl>https://test.overflowhub.com.au/v1/lead?id=eb7a940f-fbd8-430f-bde4-d727f093782e</a:RedirectUrl>
            <a:Commission>0</a:Commission>
            <a:Errors i:nil="true"/>
         </SellResult>
      </SellResponse>
   </s:Body>
</s:Envelope>

```
## REST
The following is an example of a REST response message:
```
{
  "IsSold": true,
  "RedirectUrl": "https://test.overflowhub.com.au/v1/lead?id=d52f5bb8-a5c1-4ec5-9019-b4adde89baf1",
  "Commission": 0,
  "Errors": null
}

```
# Example Response With Validation Errors

## SOAP
The following is an example of a SOAP response message:
```
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" xmlns:u="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
   <s:Header>
      <o:Security s:mustUnderstand="1" xmlns:o="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd">
         <u:Timestamp u:Id="_0">
            <u:Created>2022-09-12T13:16:10.138Z</u:Created>
            <u:Expires>2022-09-12T13:21:10.138Z</u:Expires>
         </u:Timestamp>
      </o:Security>
   </s:Header>
   <s:Body>
      <SellResponse xmlns="http://tempuri.org/">
         <SellResult xmlns:a="http://schemas.datacontract.org/2004/07/MarketOverflow.Soap.Contracts.DataContracts" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:IsSold>false</a:IsSold>
            <a:RedirectUrl i:nil="true"/>
            <a:Commission>0</a:Commission>
            <a:Errors>
               <a:SellError>
                  <a:Code>422</a:Code>
                  <a:Message>FirstName is required.</a:Message>
               </a:SellError>
               <a:SellError>
                  <a:Code>422</a:Code>
                  <a:Message>LastName is required.</a:Message>
               </a:SellError>
            </a:Errors>
         </SellResult>
      </SellResponse>
   </s:Body>
</s:Envelope>

```
## REST
The following is an example of a REST response message:
```
{
  "IsSold": false,
  "RedirectUrl": null,
  "Commission": 0,
  "Errors": [
    {
      "Code": "422",
      "Message": "FirstName is required."
    },
    {
      "Code": "422",
      "Message": "LastName is required."
    }
  ]
}
```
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

# Process
## Authentication
Before the affiliates can communicate to our API, they must secure the username 
and password, which will be required in submitting customer loan data.
### SOAP
Our SOAP API uses [WS-Security](https://en.wikipedia.org/wiki/WS-Security).
```
<soapenv:Envelope xmlns:mar="http://schemas.datacontract.org/2004/07/MarketOverflow.Soap.Contracts.DataContracts" xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:tem="http://tempuri.org/">
   <soapenv:Header>
      <wsse:Security soapenv:mustUnderstand="1" xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:wsu="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
         <wsse:UsernameToken>
            <wsse:Username>ovf</wsse:Username>
            <wsse:Password>3KQcd+P$</wsse:Password>
         </wsse:UsernameToken>
      </wsse:Security>
   </soapenv:Header>  
</soapenv:Envelope>

```
### REST
Our REST API uses [Basic Authentication](https://swagger.io/docs/specification/authentication/basic-authentication/).

You must encode your given username and password joined by a single colon using [base64](https://en.wikipedia.org/wiki/Base64).

You can try encoding sample credentials [here](https://www.base64encode.org).

This value must be supplied in the request header **Authorization: Basic <base64_encoded_credentials>**.

**Example Credentials**: Username: **ovf**  Password: **3KQcd+P$**

**Request Header**: Authorization: **Basic b3ZmIDozS1FjZCtQJA==**

In addition, the API is only accessible via [HTTPS](https://en.wikipedia.org/wiki/HTTPS).


## Customer Loan data as Parameters
Collect the information needed for the loan application from your site, which will be filled as 
parameters to the SOAP message/envelope.  For information about SOAP envelope, please see 
https://www.w3.org/TR/2000/NOTE-SOAP-20000508/.

## Request Submission
Submit the request to the API with the required data/parameters. Please see section 

## Overflow Response
Overflow API returns a response message indicating if the application was accepted or denied.

If the application is accepted, the customer must complete the process with the lender that 
accepted the application. The **RedirectUrl** parameter in the response message provides the URL 
to complete the process.

```
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <SellResponse xmlns="http://tempuri.org/">
         <SellResult xmlns:a="http://schemas.datacontract.org/2004/07/Leadmarketplace.Pingtree.Contract" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Commission>0</a:Commission>
            <a:ErrorMessage/>
            <a:LeadGenName/>             
<a:RedirectUrl>https://www.overflow.com.au/v1/lead?lid=190EBFE37ED-69671EC272F-AB52256737-2EE416FDD6F-16-X03</a:RedirectUrl>
            <a:Sold>true</a:Sold>
         </SellResult>
      </SellResponse>
   </s:Body>
</s:Envelope>
```
If the application is denied, the Sold parameter will return a false response.
```
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <SellResponse xmlns="http://tempuri.org/">
         <SellResult xmlns:a="http://schemas.datacontract.org/2004/07/Leadmarketplace.Pingtree.Contract" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Commission>0.0000</a:Commission>
            <a:ErrorMessage/>
            <a:LeadGenName/>
            <a:RedirectUrl/>
            <a:Sold>false</a:Sold>
         </SellResult>
      </SellResponse>
   </s:Body>
</s:Envelope>


```
# Request Parameter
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
   <td colspan="4" >Lead
   </td>
  </tr>
  <tr>
   <td>LeadGenReferenceId
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>Affiliate Unique Lead Id
   </td>
  </tr>
  <tr>
   <td>LeadgenSite
   </td>
   <td>String
   </td>
   <td>Optional
   </td>
   <td>Affiliate Website

e.g.  www.affiliatesite.com.au
   </td>
  </tr>
  <tr>
   <td>LeadGenUsername
   </td>
   <td>String
   </td>
   <td>Required
   </td>
   <td>Affiliate User Name. Request from Overflow
   </td>
  </tr>
  <tr>
   <td>LeadGenPassword
   </td>
   <td>String
   </td>
   <td>Required
   </td>
   <td>Affiliate Password. Request from Overflow
   </td>
  </tr>
  <tr>
   <td>HasOpenLoan
   </td>
   <td>Bool
   </td>
   <td>Optional
   </td>
   <td>This field is used to determine if the customer has an open loan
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
   <td>MedicareNo
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>The medicare number of the customer.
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
   <td>ReqLoanAmount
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
   <td>IpAddress
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>The IP address of the customer.
   </td>
  </tr>
  <tr>
   <td>Product
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>This field is where the Product Description can be determined.  
Valid values are:
 
    SACC 
    MACC
    PL	
   </td>
  </tr>
  <tr>
   <td>IsSecured
   </td>
   <td>bool
   </td>
   <td>Optional
   </td>
   <td>This is a Boolean field to determine if the loan is secured.  true/false
   </td>
  </tr>
  <tr>
   <td>BankDetailsJsonData
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>Bank Statement JSON data in String format
   </td>
  </tr>
  <tr>
   <td>CustomValues
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>AcceptAntiHawking
   </td>
   <td>bool
   </td>
   <td>Required (if Immediate Response this must be True)
   </td>
   <td>This is a Boolean field to determine if the lead accepts the anti hawking conditions.  true/false
   </td>
  </tr>
  <tr>
   <td colspan="4" >Address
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
   <td>PostCode
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address' postcode of the customer.
   </td>
  </tr>
  <tr>
   <td>DateFrom
   </td>
   <td>datetime
   </td>
   <td>Required
   </td>
   <td>The date from which the customer has resided at the address.  
Format required  YYYY-MM-DD.

e.g. 1976-10-20
   </td>
  </tr>
  <tr>
   <td>AutoEmail
   </td>
   <td>Bool
   </td>
   <td>Optional
   </td>
   <td>Subscription to receive email notification,  
true/false
   </td>
  </tr>
  <tr>
   <td>AutoSMS 
   </td>
   <td>Bool 
   </td>
   <td>Optional
   </td>
   <td>Subscription to receive SMS notification,  
true/false
   </td>
  </tr>
  <tr>
   <td colspan="4" >State
   </td>
  </tr>
  <tr>
   <td>Code
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address' state code of the customer.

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
   <td>Name
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address' state name of the customer and it (should be the following below.)

  Queensland  
  New South Wales
  South Australia
  Tasmania
  Victoria
  Western Australia
  Northern Territory
  Australian Capital Territory

   </td>
  </tr>
  <tr>
   <td colspan="4" >Contact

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
   <td>Email2

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The secondary email of the customer.

   </td>
  </tr>
  <tr>
   <td>Landline

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The landline or home phone of the customer.

   </td>
  </tr>
  <tr>
   <td>Mobile

   </td>
   <td>string

   </td>
   <td>Required

   </td>
   <td>The mobile of the customer.

   </td>
  </tr>
  <tr>
   <td colspan="4" >Bank

   </td>
  </tr>
  <tr>
   <td>SortCode

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The bank's sort code or BSB of the customer.

   </td>
  </tr>
  <tr>
   <td>AccountNumber

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The bank's account number of the customer.

   </td>
  </tr>
  <tr>
   <td>AccountName

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The bank's account name of the customer.

   </td>
  </tr>
  <tr>
   <td>BankName

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The customer’s bank name.

   </td>
  </tr>
  <tr>
   <td colspan="4" >Employer

   </td>
  </tr>
  <tr>
   <td>Address

   </td>
   <td>Address

   </td>
   <td>Optional

   </td>
   <td>The address of the customer’s employer.

   </td>
  </tr>
  <tr>
   <td>Contact

   </td>
   <td>Contact

   </td>
   <td>Optional

   </td>
   <td>The contact of the customer’s employer. E.g. Landline Number

   </td>
  </tr>
  <tr>
   <td>Name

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
   <td>TimeAtEmployer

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
   <td>Industry

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The industry of employer of the customer.

   </td>
  </tr>
  <tr>
   <td colspan="4" >Income

   </td>
  </tr>
  <tr>
   <td>NetPay

   </td>
   <td>double

   </td>
   <td>Required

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
   <td>Required

   </td>
   <td>The pay frequency of customer. Valid values are

    Weekly
    Fortnightly
    Monthly


   </td>
  </tr>
  <tr>
   <td>Other

   </td>
   <td>double

   </td>
   <td>Optional

   </td>
   <td>The other monthly income of the customer.  
No currency symbols or comma separations.  
Format: 1000.00

   </td>
  </tr>
  <tr>
   <td>Benefits

   </td>
   <td>double

   </td>
   <td>Optional

   </td>
   <td>The monthly income from benefits of the customer. No currency symbols or comma separations.  
Format: 1000.00

   </td>
  </tr>
  <tr>
   <td>NextPayDate

   </td>
   <td>datetime

   </td>
   <td>Required

   </td>
   <td>The next pay date of the customer. 
Format required YYYY-MM-DD.

e.g. 2018-06-05

   </td>
  </tr>
  <tr>
   <td>FollowingPayDate

   </td>
   <td>datetime

   </td>
   <td>Optional

   </td>
   <td>The following pay date of the customer. 
Format required YYYY-MM-DD.

e.g. 2018-06-20

   </td>
  </tr>
  <tr>
   <td>IsDirectDeposit

   </td>
   <td>bool

   </td>
   <td>Optional

   </td>
   <td>Field to use for checking If the customer doesn't get paid through direct deposit.  
true/false

   </td>
  </tr>
  <tr>
   <td colspan="4" >Expense

   </td>
  </tr>
  <tr>
   <td>Frequency

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The expense frequency of customer.

    Weekly
    Fortnightly
    Monthly
   </td>
  </tr>
  <tr>
   <td>Rent

   </td>
   <td>double

   </td>
   <td>Optional

   </td>
   <td>The rent/mortgage amount of customer.  
No currency symbols or comma separations. 
Format: 1000.00

   </td>
  </tr>
  <tr>
   <td>LoanCommitments

   </td>
   <td>double

   </td>
   <td>Optional

   </td>
   <td>The other loan commitments of the customer. No currency symbols or comma separations.  
Format: 1000.00

   </td>
  </tr>
  <tr>
   <td>Other

   </td>
   <td>other

   </td>
   <td>Optional

   </td>
   <td>The other expenses of the customer. No currency symbols or comma separations. 
Format: 1000.00

   </td>
  </tr>
  <tr>
   <td colspan="4" >Bank Statement Processing

   </td>
  </tr>
  <tr>
   <td>TermsAgreed

   </td>
   <td>Bool

   </td>
   <td>Required (if NoBankStatement is True)

   </td>
   <td>Field to demonstrate the customer agreed to Overflow’s Terms and Conditions.

   </td>
  </tr>
  <tr>
   <td>NoBankStatement

   </td>
   <td>Bool

   </td>
   <td>Optional

   </td>
   <td>Field to use for checking If the customer will be processed without the bank statement. 

true/false

   </td>
  </tr>
</table>

# Example Request
## SOAP
The following is an example loan application request using SOAP:
```
<soapenv:Envelope
    xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
    xmlns:tem="http://tempuri.org/"
    xmlns:lead="http://schemas.datacontract.org/2004/07/Leadmarketplace.Pingtree.Contract">
    <soapenv:Header/>
    <soapenv:Body>
        <tem:Sell>
            <tem:lead>
               <lead:AcceptAntiHawking>true</lead:AcceptAntiHawking>
                <lead:Address>
                    <lead:City>Mount Pleasant</lead:City>
                    <lead:DateFrom>2016-10-12</lead:DateFrom>
                    <lead:PostCode>6153</lead:PostCode>
                    <lead:State>
                        <lead:Code>WA</lead:Code>
                        <lead:Name>Western Australia</lead:Name>
                    </lead:State>
                    <lead:Street>Parkside Avenue</lead:Street>
                    <lead:StreetNumber>22</lead:StreetNumber>
                    <lead:UnitNumber>1D</lead:UnitNumber>
                </lead:Address>
                <lead:Bank>
                    <lead:AccountName>Credit24 Test</lead:AccountName>
                    <lead:AccountNumber>123456</lead:AccountNumber>
                    <lead:BankName>NAB</lead:BankName>
                    <lead:SortCode>000000</lead:SortCode>
                </lead:Bank>
             <lead:BankDetailsJsonData />             
                <lead:Contact>
                     <lead:Email>test@overflow.com.au</lead:Email>
                    <lead:Email2>test2@overflow.com.au</lead:Email2>
                    <lead:Landline></lead:Landline>
                    <lead:Mobile>0431245665</lead:Mobile>
                </lead:Contact>
                <lead:CustomValues></lead:CustomValues>
                <lead:DateOfBirth>1981-12-30T00:00:00</lead:DateOfBirth>
                <lead:DriversLicense>96541248</lead:DriversLicense>
                <lead:Employer>
                    <lead:Address>
                        <lead:City>Highway</lead:City>
                        <lead:DateFrom>2018-08-27T21:06:45.9753426+10:00</lead:DateFrom>
                        <lead:PostCode>3644</lead:PostCode>
                        <lead:State>
                            <lead:Code>NSW</lead:Code>
                            <lead:Name>New South Wales</lead:Name>
                        </lead:State>
                        <lead:Street>Goulburn</lead:Street>
                        <lead:StreetNumber>6915</lead:StreetNumber>
                        <lead:UnitNumber>1</lead:UnitNumber>
                    </lead:Address>
                    <lead:Contact>
                        <lead:Email>test@test.com.au</lead:Email>
                        <lead:Email2></lead:Email2>
                        <lead:Landline>0477095252</lead:Landline>
                        <lead:Mobile>0477095252</lead:Mobile>
                    </lead:Contact>
                    <lead:Industry>Apparel</lead:Industry>
                    <lead:JobTitle>Engineer</lead:JobTitle>
                    <lead:Name>Test Company</lead:Name>
                    <lead:TimeAtEmployer>3 months to 1 year</lead:TimeAtEmployer>
                </lead:Employer>
                <lead:EmploymentStatus>Full time</lead:EmploymentStatus>
                <lead:Expense>
                    <lead:Frequency>Fortnightly</lead:Frequency>
                    <lead:LoanCommitments>200</lead:LoanCommitments>
                    <lead:Other>0</lead:Other>
                    <lead:Rent>1000</lead:Rent>
                </lead:Expense>
                <lead:FirstName>John</lead:FirstName>
                <lead:HasOpenLoan>false</lead:HasOpenLoan>
                <lead:Income>
                    <lead:Benefits>201</lead:Benefits>
                    <lead:FollowingPayDate>2018-09-05T00:00:00</lead:FollowingPayDate>
                    <lead:IsDirectDeposit>false</lead:IsDirectDeposit>
                    <lead:NetPay>4800</lead:NetPay>
                    <lead:NextPayDate>2019-02-15</lead:NextPayDate>
                    <lead:Other>100</lead:Other>
                    <lead:PayFrequency>Monthly</lead:PayFrequency>
                </lead:Income>
                <lead:IpAddress>127.0.0.1</lead:IpAddress>
				<lead:IsSecured>false</lead:IsSecured>
                <lead:LastName>Doeyd</lead:LastName>
                <lead:LeadGenPassword>H*uj7zpyfoB</lead:LeadGenPassword>
                <lead:LeadGenReferenceId>1</lead:LeadGenReferenceId>
                <lead:LeadGenUsername>OverflowTest</lead:LeadGenUsername>
                <lead:LeadgenSite>https://www.test.com.</lead:LeadgenSite>
                <lead:LoanPurpose>Utilities</lead:LoanPurpose>
                <lead:MedicareNo>123</lead:MedicareNo>
                <lead:Notification>
                    <lead:AutoEmail>true</lead:AutoEmail>
                    <lead:AutoSMS>false</lead:AutoSMS>
                </lead:Notification>
                <lead:ReqLoanAmount>1500</lead:ReqLoanAmount>
                <lead:ResidentialStatus>Living with friends / family</lead:ResidentialStatus>
                <lead:TermsAgreed>
                    <lead:NoBankStatement>false</lead:NoBankStatement>
                </lead:TermsAgreed>
                <lead:Title>Ms.</lead:Title>
            </tem:lead>
        </tem:Sell>
    </soapenv:Body>
</soapenv:Envelope>
```

## REST
The following is an example loan application request using REST:
```
{
  "LeadGenUsername": "string",
  "LeadGenPassword": "string",
  "LeadGenReferenceId": "string",
  "LeadgenSite": "string",
  "HasOpenLoan": true,
  "Title": "string",
  "FirstName": "string",
  "LastName": "string",
  "DateOfBirth": "2022-01-18T06:33:52.037Z",
  "DriversLicense": "string",
  "MedicareNo": "string",
  "ResidentialStatus": "string",
  "EmploymentStatus": "string",
  "Address": {
    "UnitNumber": "string",
    "StreetNumber": "string",
    "Street": "string",
    "City": "string",
    "State": {
      "Code": "string",
      "Name": "string"
    },
    "PostCode": "string",
    "DateFrom": "2022-01-18T06:33:52.037Z"
  },
  "Contact": {
    "Email": "string",
    "Email2": "string",
    "Landline": "string",
    "Mobile": "string"
  },
  "Bank": {
    "SortCode": "string",
    "AccountNumber": "string",
    "AccountName": "string",
    "BankName": "string"
  },
  "Employer": {
    "Address": {
      "UnitNumber": "string",
      "StreetNumber": "string",
      "Street": "string",
      "City": "string",
      "State": {
        "Code": "string",
        "Name": "string"
      },
      "PostCode": "string",
      "DateFrom": "2022-01-18T06:33:52.037Z"
    },
    "Contact": {
      "Email": "string",
      "Email2": "string",
      "Landline": "string",
      "Mobile": "string"
    },
    "Name": "string",
    "JobTitle": "string",
    "TimeAtEmployer": "string",
    "Industry": "string"
  },
  "Income": {
    "NetPay": 0,
    "PayFrequency": "string",
    "Other": 0,
    "Benefits": 0,
    "NextPayDate": "2022-01-18T06:33:52.037Z",
    "FollowingPayDate": "2022-01-18T06:33:52.037Z",
    "IsDirectDeposit": true
  },
  "Expense": {
    "Frequency": "string",
    "Rent": 0,
    "LoanCommitments": 0,
    "Other": 0
  },
  "ReqLoanAmount": 0,
  "LoanPurpose": "string",
  "IpAddress": "string",
  "Product": "string",
  "IsSecured": "string",
  "BankDetailsJsonData": "string",
  "CustomValues": "string",
  "OwnVehicle": true,
  "Notification": {
    "AutoEmail": true,
    "AutoSMS": true
  },
  "TermsAgreed": {
    "NoBankStatement": true
  },
  "BankStatementProcessing": {
    "TermsAgreed": true,
    "NoBankStatement": true
  },
  "AcceptAntiHawking": true
}
```
# Response
Overflow returns the following fields in our response:
<table>
  <tr>
   <td><strong>Parameter</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>Sold
   </td>
   <td>Indicates the request status, expected values are: 


True – if the request is a success.

False – if failed request.
   </td>
  </tr>
  <tr>
   <td>RedirectUrl
   </td>
   <td>This will return a URL to which the customer must be redirected in order to complete the application. 
   </td>
  </tr>
  <tr>
   <td>ErrorMessage
   </td>
   <td>The service will provide message if the authentication credential is invalid.
   </td>
  </tr>
</table>

# Example Response
## SOAP
The following is an example of a SOAP response message:
```
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <SellResponse xmlns="http://tempuri.org/">
         <SellResult xmlns:a="http://schemas.datacontract.org/2004/07/Leadmarketplace.Pingtree.Contract" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Commission>0</a:Commission>
            <a:ErrorMessage/>
            <a:LeadGenName/>             
<a:RedirectUrl>https://www.overflow.com.au/v1/lead?lid=190EBFE37ED-69671EC272F-AB52256737-2EE416FDD6F-16-X03</a:RedirectUrl>
            <a:Sold>true</a:Sold>
         </SellResult>
      </SellResponse>
   </s:Body>
</s:Envelope>
```
## REST
The following is an example of a REST response message:
```
{
  "Sold": true,
  "RedirectUrl": "string",
  "ErrorMessage": "string",
  "LeadGenName": "string",
  "Commission": 0
}
```
# Validations
Validation helps us to ensure that the user encoded values are in the correct format, making sure that submitted data will work successfully with our applications. List validation list down values that can be used to fill up a particular field or parameter. Format validation check fields are in the correct form. And, Required validation marks the field as mandatory.

## List Validation
<table>
  <tr>
   <td><strong>Validation / Error Message</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>Error: Title value does not match the expected values
   </td>
   <td>Expected values are:  \
<strong><em>    "Mr" \
    "Mrs" \
    "Ms" \
    "Miss"</em></strong> \

   </td>
  </tr>
  <tr>
   <td>Error: PayFrequency does not match the expected values
   </td>
   <td>Expected values are: 
<p>
<strong><em>    "Weekly"</em></strong>
<p>
<strong><em>    "Fortnightly"</em></strong>
<p>
<strong><em>    "Monthly" </em></strong>
   </td>
  </tr>
  <tr>
   <td>Error: EmploymentStatus does not match the expected values
   </td>
   <td>Expected values are:
<p>
<strong><em>    "Full Time" \
    "Part Time" </em></strong>
<p>
<strong><em>    "Selfemployed" \
    "Centrelink" \
    "unemployed" </em></strong>
   </td>
  </tr>
  <tr>
   <td>Error: Residential Status does not match the expected values
   </td>
   <td>Expected values are:
<p>
<strong><em>    "Rent" \
    "Own" \
    "Living with friends/family" </em></strong>
   </td>
  </tr>
  <tr>
   <td>Error: LoanPurpose value does not match the expected values
   </td>
   <td>Expected values are: \
<strong><em>    "Business expenses"</em></strong>
<p>
<strong><em>    "Car Maintenance / Rego"</em></strong>
<p>
<strong><em>     "Repaying Existing Debt"</em></strong>
<p>
<strong><em>     "Child / Dependent Related Expenses”</em></strong>
<p>
<strong><em>     "Education & Training"</em></strong>
<p>
<strong><em>     "Entertainment / Leisure / Gifts"</em></strong>
<p>
<strong><em>     "Everyday" </em></strong>
<p>
<strong><em>     "Home Improvements/Goods /Furniture"</em></strong>
<p>
<strong><em>     "Luxury Purchase"</em></strong>
<p>
<strong><em>     "Medical / Dental"</em></strong>
<p>
<strong><em>     "Mortgage / Rent / Bond"</em></strong>
<p>
<strong><em>     "Personal Care"</em></strong>
<p>
<strong><em>     "Travel / Holiday"</em></strong>
<p>
<strong><em>     "Utilities" </em></strong>
<p>
<strong><em>     "Other"</em></strong>
   </td>
  </tr>
  <tr>
   <td>Error: State Code does not meet the expected values
   </td>
   <td>Expected values are:
<p>
<strong><em>    "QLD"</em></strong>
<p>
<strong><em>    "NSW"</em></strong>
<p>
<strong><em>    "SA"</em></strong>
<p>
<strong><em>    "TAS"</em></strong>
<p>
<strong><em>    "VIC"</em></strong>
<p>
<strong><em>    "WA" \
    "NT"</em></strong>
<p>
<strong><em>    "ACT"</em></strong>
   </td>
  </tr>
  <tr>
   <td>Error: State Name value does not meet the expected values
   </td>
   <td>Expected values are:
<p>
<strong><em>    "Queensland" \
    "New South Wales"</em></strong>
<p>
<strong><em>    "South Australia" \
    "Tasmania" \
    "Victoria" \
    "Western Australia" \
    "Northern Territory" \
    "Australian Capital Territory”</em></strong>
   </td>
  </tr>
  <tr>
   <td>Error: Expense Other does not match the expected values
   </td>
   <td>Expected values are:
<p>
<strong><em>    “Less than $400”</em></strong>
<p>
<strong><em>    “$400 to $599”</em></strong>
<p>
<strong><em>    “$600 to $899”</em></strong>
<p>
<strong><em>    “$900 to $1499”</em></strong>
   </td>
  </tr>
  <tr>
   <td>Error: TimeAtEmployer value does not match the expected values.
   </td>
   <td>Expected values are: 
<p>
<strong><em>    "Less than 3 months",</em></strong>
<p>
<strong><em>    "3 months to 1 year",</em></strong>
<p>
<strong><em>    "More than 1 year"</em></strong>
   </td>
  </tr>
</table>

## Input Format Validation
<table>
  <tr>
   <td>Validation / Error Message
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td>Error: Firstname value is not the correct format.
   </td>
   <td>Accepts letters only
   </td>
  </tr>
  <tr>
   <td>Error: Lastname value is not the correct format.
   </td>
   <td>Accepts letters only
   </td>
  </tr>
  <tr>
   <td>Error: DateOfBirth value does not match the expected format.
   </td>
   <td>Date Format: YYYY-MM-DD
   </td>
  </tr>
  <tr>
   <td>Error: ReqLoanAmount value is not the correct format.
   </td>
   <td>Format: 1000.00
   </td>
  </tr>
  <tr>
   <td>Error: PostCode value does not match the expected value.
   </td>
   <td>Accepts letter and number combination
   </td>
  </tr>
  <tr>
   <td>Error: DateFrom value does not meet the expected format.
   </td>
   <td><code>Date Format: YYYY-MM-DD</code>
   </td>
  </tr>
  <tr>
   <td>Error: Email value is not the correct format.
   </td>
   <td>Apply to Email1 & Email2
   </td>
  </tr>
  <tr>
   <td>Error: Landline value does not meet the expected format.
   </td>
   <td>Accepts letter and number combination
   </td>
  </tr>
  <tr>
   <td>Error: DateFrom does not meet the expected format.
   </td>
   <td><code>Date Format: YYYY-MM-DD</code>
   </td>
  </tr>
  <tr>
   <td>Error: Error: SortCode value is not the correct format.
   </td>
   <td>Accepts letter and number combination
   </td>
  </tr>
  <tr>
   <td>Error: NetPay value does not match the expected values.
   </td>
   <td>Format: 1000.00
   </td>
  </tr>
  <tr>
   <td>Error: NextPayDate does not match the expected format
   </td>
   <td><code>Date Format: YYYY-MM-DD</code>
   </td>
  </tr>
  <tr>
   <td>Error: FollowingPayDate value does not meet the expected format.
   </td>
   <td><code>Date Format: YYYY-MM-DD</code>
   </td>
  </tr>
  <tr>
   <td>Error: IsDirectDeposit does not match the expected values
   </td>
   <td>Accepts “true” or “false”, or “1” or “0”
   </td>
  </tr>
  <tr>
   <td>Error: Expense Frequency does not match the expected values
   </td>
   <td>Format: 1000.00
   </td>
  </tr>
  <tr>
   <td>Error: Expense Rent does not match the expected values
   </td>
   <td>Format:  1000.00
   </td>
  </tr>
  <tr>
   <td>Error: Loan Commitment does not match the expected values
   </td>
   <td>Format:  1000.00
   </td>
  </tr>
  <tr>
   <td>Error: AutoEmail does not match the expected values
   </td>
   <td>Accepts “true” or “false”, or “1” or “0”
   </td>
  </tr>
  <tr>
   <td>Error: AutoSMS does not match the expected values
   </td>
   <td>Accepts “true” or “false”, or “1” or “0”
   </td>
  </tr>
  <tr>
   <td>Error: NoBankStatement does not match the expected values
   </td>
   <td>Accepts “true” or “false”, or “1” or “0”
   </td>
  </tr>
</table>

## Required Field Validation
<table>
  <tr>
   <td><strong>Validation / Error Message</strong>
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td>Error: LeadGenUsername value required.
   </td>
   <td><em>Expects username provided by Overflow</em>
   </td>
  </tr>
  <tr>
   <td>Error: LeadGenPassword value required.
   </td>
   <td><em>Expects password associated with the LeadGenUsername</em>
   </td>
  </tr>
  <tr>
   <td>Error: FirstName value Required.
   </td>
   <td><em>If First Name is null or white space</em>
   </td>
  </tr>
  <tr>
   <td>Error: LastName value Required.
   </td>
   <td><em>If Last Name is null or white space</em>
   </td>
  </tr>
  <tr>
   <td>Error: ResidentialStatus value required.
   </td>
   <td><em>If Residential Status is null or white space. Expects value from the list.</em>
   </td>
  </tr>
  <tr>
   <td>Error: EmploymentStatus value required.
   </td>
   <td><em>If Employement Status is null or white space</em>
   </td>
  </tr>
  <tr>
   <td>Error: ReqLoanAmount value required.
   </td>
   <td><em>If Requested Loan Amount is null or white space. Expects currency value.</em>
   </td>
  </tr>
  <tr>
   <td>Error: LoanPurpose value required.
   </td>
   <td><em>If Loan Purpose is null or white space. Expects value from the list.</em>
   </td>
  </tr>
  <tr>
   <td>Error: StreetNumber value required.
   </td>
   <td><em>If Street Number is null or white space</em>
   </td>
  </tr>
  <tr>
   <td>Error: Street value required.
   </td>
   <td><em>If Street Name is null or white space in the Address section </em>
   </td>
  </tr>
  <tr>
   <td>Error: City value required.
   </td>
   <td><em>If City is null or white space in the Address section</em>
   </td>
  </tr>
  <tr>
   <td>Error: PostalCode value required.
   </td>
   <td><em>If Postal Code is null or white space in the Address section</em>
   </td>
  </tr>
  <tr>
   <td>Error: State Code value required.
   </td>
   <td><em>If State Code (e.g.  NSW, VC, etc.) is null or white space in the State section</em>
   </td>
  </tr>
  <tr>
   <td>Error: State Name value required.
   </td>
   <td><em>If State Name (e.g.  New South Wales, etc.) is null or white space in the State section</em>
   </td>
  </tr>
  <tr>
   <td>Error: Email value required.
   </td>
   <td><em>If Email address is null or white space in the Contact section</em>
   </td>
  </tr>
  <tr>
   <td>Error: Mobile value required.
   </td>
   <td><em>If Mobile number is null or white space in the Contact section</em>
   </td>
  </tr>
  <tr>
   <td>Error: LandLine value required.
   </td>
   <td><em>If Landline number is null or white space in the Contact section</em>
   </td>
  </tr>
  <tr>
   <td>Error: EmployerName value required.
   </td>
   <td><em>If Employer Name is null or white space</em>
   </td>
  </tr>
  <tr>
   <td>Error: NetPay value required.
   </td>
   <td><em>If NetPay is null or white space. Expects currency value.</em>
   </td>
  </tr>
  <tr>
   <td>Error: PayFrequency value required.
   </td>
   <td><em>If Pay Frequency is null or white space. Expects values from the list.</em>
   </td>
  </tr>
  <tr>
   <td>Error: NextPayDate value required.
   </td>
   <td><em>If Next Pay Date is null or white space. Expects date value (YYYY-MM-DD)</em>
   </td>
  </tr>
  <tr>
   <td>Error: TimeAtEmployer value required.
   </td>
   <td><em>If TimeAtEmployer is null or white space in the Employer section</em>
   </td>
  </tr>
</table>

# Validation Response
When a validation error occurs in the posting of data, the API will return a response indicating the validation error.  See samples below.

```
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <SellResponse xmlns="http://tempuri.org/">
         <SellResult xmlns:a="http://schemas.datacontract.org/2004/07/Leadmarketplace.Pingtree.Contract" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Commission>0</a:Commission>
            <a:ErrorMessage>Error: Bank statement value required.;</a:ErrorMessage>
            <a:LeadGenName/>
            <a:RedirectUrl i:nil="true"/>
            <a:Sold>false</a:Sold>
         </SellResult>
      </SellResponse>
   </s:Body>
</s:Envelope>
```

```
{
  "Sold": false,
  "RedirectUrl": "",
  "ErrorMessage": "Error: Invalid Username And Password",
  "LeadGenName": "",
  "Commission": 0
}
```
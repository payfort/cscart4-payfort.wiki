

# About this Document

This document describes our add-on for CS-Cart platform and includes information on how to use it with your APS Backoffice. 
## Intended audience

This document was created for users to integrate the Amazon Payment Services CS-Cart add-on with their CS-Cart application. 

# Installation
## From Admin Panel
1. Login to [Admin Panel] of CS-Cart website 
1. Navigate to Add-ons → Manage Add-ons -> CS-Cart 
1. Click on gear button to select the option Manual Installation from header Section 
1. Click on “Local” and choose the add-on zip file 
1. Navigate to Add-ons → Manage Add-ons -> Amazon Payment Services, check the status if not Active then Activate it 
1. Follow the configuration steps mentioned in Step 3 
## From Backend Server
1. Login to [Admin Panel] of CS-Cart website 
1. Navigate to Add-ons → Manage Add-ons -> CS-Cart 
1. Click on gear button to select the option Manual Installation from header Section 
1. Click on “Server” and choose the add-on zip file at remote location. 
1. Navigate to Add-ons → Manage Add-ons -> Amazon Payment Services, check the status if not Active then Activate it 
1. Follow the configuration steps mentioned in Step 3 
## From a Remote URL
1. Login to [Admin Panel] of CS-Cart website 
1. Navigate to Add-ons → Manage Add-ons -> CS-Cart 
1. Click on gear button to select the option Manual Installation from header Section 
1. Click on “Url” and enter the link for  add-on zip file at remote location. 
1. Navigate to Add-ons → Manage Add-ons -> Amazon Payment Services, check the status if not Active then Activate it 
1. Follow the configuration steps mentioned in Step 3 
## Configuration

Follow the below instruction to access configuration page of APS CS-Cart add-on:  

1. Navigate to Administration -> Payment method 
1. Under Configure section find a payment methods names as “Amazon Payment Services” 
1. Click on Title(“Amazon Payment Services”) to configure the add-on 



# Configurations Fields
|Configuration Type| Configuration Description|
|------------------|--------------------------|
|Merchant Identifier |You can obtain the value of these fields from the APS account. 
|Access Code |You can obtain the value of these fields from the APS account. 
|Request SHA Phrase |You can obtain the value of these fields from the APS account. 
|Response SHA Phrase |You can obtain the value of these fields from the APS account. 
|Sandbox Mode| You can change the behavior of the add-on to decide whether it will work in Sandbox mode (Used on stage server for testing and dummy payment capture) or in Live mode (Used on Live server for real payment capture) 
|Command |- AUTHORIZATION: If the command is set as “AUTHORIZATION” then the order amount will not be deducted from the user card/bank at the time of placing the order. Merchants need to manually capture it from the APS Back Office or from the Order detail page in the CS-Cart admin panel. - PURCHASE :If the command is set as “PURCHASE” then the order amount will be deducted from the user card/bank at the time of placing the order. 
|SHA Type |This is the algorithm that add-on and APS will use to verify the request and response. Keep it the same APS account. 
|Gateway Currency| In the case of a multi-currency, CS-Cart set a default currency for the store and allow the customer to choose any supported currency. In this scenario this field decides while interacting with APS which currency will be used. If it is set as “Front” then interaction will happen in customer chosen currency and if it is set as “Base” then CS-Cart store default currency will be used. If a merchant is not using multicurrency, it means base currency and front currency are the same. 
|Enable Tokenization| This option is to enable customers to have an option to save their card information on APS system securely. Save My Card button will be shown in Debit/Credit Card and Instalment payment options. Customers can also access their saved card information on My Account page of the CS-Cart.  
|Debug Mode| If Debug mode is enabled all transaction logs will be saved. Logs can be checked here [Your site root folder]/system/storage/logs/ 
| Host to Host URL| This is used as a Webhook URL. Host to Host URL needs to be set in the APS account for feedback and transaction notifications. 
|Logs| You can check the logs on click the links. 
|Cronjob| Check the Url for the cron jobs.  

# Credit / Debit Card
|Configuration Type| Configuration Description|
|------------------|--------------------------|
|Enabled |- Yes : To enable this payment option .- No : To disable this payment option 
|Integration Type |There are three types of integration available and merchants can select any type as per requirements. - Redirection Users will be redirected to APS website to enter the payment details on APS hosted page. - Standard Checkout Users will stay on the merchant checkout page but an APS checkout form will open in Iframe to enter the payment details. The form is hosted by APS.- Hosted Checkout: Users will stay on the CS-Cart checkout page, card form will be hosted by the CS-Cart. Communication will happen host to host between CS-Cart and APS. 
|Show Mada Branding| Enable if you wish to display the mada logo on the checkout page with all mada branding guidelines. 
|Show Meeza Branding| Enable if you wish to display the meeza logo on the checkout page with all meeza branding guidelines. 
|Mada Bins |Mada Bins can be managed from here. In future if new bins get introduced then it can be supported by adding here. All latest bins are supported here by setting a default value of this field. Note : Please do not change any of the below BINs configuration unless it is instructed by APS Integration team. For further inquiries: integration-ps@amazon.com 
|Meeza Bins |Meeza Bins can be managed from here. In future if new bins get introduced then it can be supported by adding here. All latest bins are supported here by setting a default value of this field. Note : Please do not change any of the below BINs configuration unless it is instructed by APS Integration team. For further inquiries: integration-ps@amazon.com 

# Apple Pay
|Configuration Type| Configuration Description|
|------------------|--------------------------|
|Enabled | Yes : To enable this payment option. No : To disable this payment option  
|Enabled Apple Pay in product page|Yes : To enable this payment option. No : To disable this payment option  
|Enabled Apple Pay in cart page|Yes : To enable this payment option No : To disable this payment option  
|Apple Pay Button Types |The type of Apple pay button can be chosen here. 
|SHA Type |This is the algorithm that add-on and APS will use to verify the request and response. Keep it the same APS account. 
|Access Code |You can obtain the value of the field from the APS account. 
| Request SHA Phrase |You can obtain the value of the field from the APS account. 
| Response SHA Phrase |You can obtain the value of the field from the APS account. 
| Domain Name |Domain name on which CS-Cart system is running. 
|Display Name |Domain name on which CS-Cart system is running. 
|Supported Networks |The list of Cards Brands can be chosen to be available in Apple Pay. 
|Production Key |The key used for generating the certificate in your Apple Pay account. 
|Certificate File |By clicking on this link you can upload the payment processing certificates that you received from Apple while setting up Apple pay certificate. 
|Upload Apple Pay Certificates |By clicking on this link you can upload the payment processing certificates that you received from Apple while setting up Apple pay certificate key file. 

# NAPS
|Configuration Type| Configuration Description|
|------------------|--------------------------|
| Enabled |- Yes : To enable this payment option - No : To disable this payment option 

# KNET 
|Configuration Type| Configuration Description|
|------------------|--------------------------|
|Enabled |- Yes : To enable this payment option. - No : To disable this payment option 

# Visa Checkout 
|Configuration Type| Configuration Description|
|------------------|--------------------------|
|Enabled |- Yes : To enable this payment option - No : To disable this payment option 
|Integration Type| There are two types of integration available and Merchant can select any type as per his requirements. - Redirection Users will be redirected to the service provider website to enter the payment details. - Hosted Checkout :Users will stay on the CS-Cart checkout page and on clicking the Visa Checkout button a Visa Checkout popup will open to complete the checkout. 
|API Key |This will be provided by Amazon Payment Services. 
|Profile ID |This will be provided by Amazon Payment Services. 

# Installments
|Configuration Type| Configuration Description|
|------------------|--------------------------|
|Enabled |- Yes : To enable this payment option - No : To disable this payment option 
|Integration Type |There are three types of integration available and Merchant can select any type as per his requirements. - Redirection :Users will be redirected to APS website to enter the payment details on APS hosted page. - Standard Checkout: Users will stay on the merchant checkout page but an APS checkout form will open in Iframe to enter the payment details. The form is hosted by APS. - Hosted Checkout:Users will stay on the CS-Cart checkout page, card form will be hosted by the CS-Cart. Communication will happen host to host between CS-Cart and APS. 
|Installment Order Purchase minimum limit (SAR) |Default Value: 1100. The minimum order total amount (including Tax) required in SAR to place the order with installment. It should be the same as the installment plan threshold set in APS back office.  
|Installment Order Purchase minimum limit (AED) |Default Value: 1100. The minimum order total amount (including Tax) required in AED to place the order with installment. It should be the same as the installment plan threshold set in APS back office.  
|Installment Order Purchase minimum limit (EGP)| Default Value: 1100. The minimum order total amount (including Tax) required in EGP to place the order with installment. It should be the same as the installment plan threshold set in APS back office.  
| Show Issuer Name| Enable if you wish to display the Bank/Issuer Name on the checkout page while showing the installment plans.  
|Show Issuer Logo |Enable via checking the box if you wish to display the Bank/Issuer logo on the checkout page while showing the installment plans.  Note:  In case of saved cards, the first 6 digits of the saved (masked) card will be used to fetch the installment plan. Merchants should enable the masking strategy in APS Backoffice accordingly for hosted installments payment options to work with saved cards.  

To change card masking in APS Backoffice navigate to  

Merchant Management > Technical Settings > Merchant Page: Select Visa, MC or Amex.  



# Valu
|Configuration Type| Configuration Description|
|------------------|--------------------------|
|Enabled |- Yes : To enable this payment option .- No : To disable this payment option 
|VALU Order Purchase minimum limit in EGP |The minimum order total amount (including Tax) required to place the order with Valu. 

# Capture, Void & Refund

## Capture

Full and partial captures are supported. 

### How to capture full amount from Order Detail page:  
1) Go to the order detail page 
1) Go to Amazon Payment Services tab under Order History section  
1) Enter the order total amount 
1) Click on Capture button 


### How to capture partial amount from Order Detail page:  
1) Go to the order detail page 
1) Go to Amazon Payment Services tab under Order History section  
1) Enter the amount you want to capture 
1) Click on Capture button 
#  Void 
## How to void an order from Order Detail page 
1) Go to the order detail page 
1) Go to Amazon Payment Services tab under Order History section  
1) Click on Void button 
- In case of Capture and Void events triggered from the APS Back office, results will be reflected to the CS-Cart admin panel using web-hooks (Check Host to Host URL option in configuration settings). 

# Refund 

For refunds, CS-Cart doesn’t support refunds so our add-on is providing it. 

## How to Refund an order from Order Detail page 
1. Go to the order detail page 
1. Go to Amazon Payment Services tab under Order History section  
1. Enter the amount you want to refund 
1. Click on Refund button 
- In case of Refund events triggered from the APS Back-office, results will be reflected to the CS-Cart admin panel using web-hooks (Check Host to Host URL option in configuration settings). 
- For the orders that are placed with the Authorization command, Refund will be active after the amounts are captured. Amounts more than captures can’t be refunded 
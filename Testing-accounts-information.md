# PayPal Sandbox: Testing accounts information
> **All transactions handled by PayPal Sandbox are fictitious.**  
> **Information below are only for tests and can only be used in a** [PayPal Sandbox](https://developer.paypal.com/developer/accounts/) **environment.**

## Admin settings
Go to `ACP > Extension > PayPal Donation > PayPal IPN features` and set one of the following PayPal Sandbox Accounts
* For `$` (USD) currency: merchant-usd@ppde-testing.tld
* For `€` (EUR) currency: merchant-eur@ppde-testing.tld

_Note: You can enable or not the option_ `Sandbox only for founder`.  
_If set to yes, only founders can test the extension with PayPal Sandbox_

## Donors User Guide
* Make a donation
* Check that your are redirected on PayPal Test Store  
**CAUTION: If you don't see** `Test Store` **check your ACP settings**
![Test Store](http://skouat.github.io/ext_paypal_donation/images/ppde_paypal_config_01.png)
* Use the following credentials
    * For `$` (USD) currency:  
      email: buyer-usd@ppde-testing.tld  
      password: `buyer-usd`
    * For `€` (EUR) currency:  
      email: buyer-eur@ppde-testing.tld  
      password: `buyer-eur`

_Note: If you mix currencies (eg. Making an USD donation for an EUR merchant), transactions will have  the status **pending**._
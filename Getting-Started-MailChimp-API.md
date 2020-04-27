# MailChimp  
You need a MailChimp account obviously. Create one or get access to your client's account.

## API Key
The Critical piece of information is the API Key. MailChimp already has step by step instructions to find and create an API Key [MailChimp API Keys](https://mailchimp.com/help/about-api-keys/)

## API URL
What the hell is the URL for the MailChimp API? I struggled with this for a bit. 

MailChimp has regional API subdomains and the subdomain for your account is at the beginning of your API Key. The subdomain is formatted as **[countrycode][2-digits numeric]**. 

For example: If your API Key starts with US10 then the specific API URL for your account will become **https://US10.api.mailchimp.com/3.0/**

## Use a REST tool
Make life easy and use a REST tool. I use [Insomnia](https://insomnia.rest/) which is a free REST tool that includes GraphQL.

Setup a GET request to your base API URL using **basic authentication**. **Username** can be anything **Password** is your MailChimp API Key

The GET request should return the API REST documentation.

## MailChimp Audience List and Merge Fields
The list of contacts in your MailChimp account is referred to as the audience. The fields in the audience list represent the data points you want to store for each contact. The merge field represents the external reference name for the audience field. Below the merge fields names are highlighted.

![Merge Fields Example](https://github.com/PixelPowerLLC/NinjaForms---Addon-MailChimp-Multi-Referral/blob/master/Merge%20Fields.jpg)

In this example the first audience field name is "First Name" and the merge field for this field is "FullName". In MailChimp content templates you would use *|Fullname|* to use the data in the field. In script like PHP or Javascript you would use "Fullname" as the key.

For example in PHP
``
    'merge_fields' => array(
                'REFEMAIL' => $referring_email,
                'RBANAME' => $rba_name,
                'REFNAME' => $referring_name,
                'REFPHONE' => $referring_phone,
                'FULLNAME' => $referral_name_2,
                'ADDRESS' => $referral_address_2,
                'PHONE' => $referral_phone_2,
                'ZIPCODE' => $referral_zip_2,
                'CITY' => $referral_city_2,
                'STATE' => $referral_state_2,
                'TYPE' => 'Potential Customer'
            )
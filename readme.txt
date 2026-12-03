=== Easy Stripe Payments & Donations ===
Contributors: ecosys365
Donate link: https://buymeacoffee.com/ecosys365
Tags: stripe, payments, donations, ecommerce, checkout
Requires at least: 5.5
Tested up to: 7.2
Requires PHP: 7.4 
Stable tag: 1.5.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

A light Stripe payment solution that automatically supports all current and future payment methods and currencies for one-time and recurring payments.

== Description ==

**Easy Stripe Payments & Donations** lets you integrate Stripe Checkout into your WordPress site with minimal setup. Perfect for payments, donations, simple eCommerce needs, services, or subscriptions. [Live Demos](https://demo.ecosys365.com) | [Official Plugin Website](https://www.payments-and-donations.com)

https://www.youtube.com/watch?v=InWG4-SO2yY

== Screenshots ==
 
1. Campaign Checkout example with donation total
2. Accept one-time and monthly payments in a single seamless checkout experience
3. Demo of an annual fitness or coaching program with custom Stripe Checkout form, image, and description
4. Admin settings page (Stripe Checkout configuration)
5. Example of received payments in the WordPress Dashboard
6. Settings to manage confirmation emails (toggle on/off)
7. Create a new Stripe subscription product without logging into Stripe
8. Edit an existing Stripe subscription product and link it with a checkout button
9. Example of a Stripe-hosted checkout page for subscription payments
10. Multi-Step Checkout Builder example combining products, donations, custom fields, and Stripe payments in a single checkout flow 

== Flexible Stripe Payment & Checkout Options ==

Choose the payment experience that fits your needs — from simple payment forms and subscriptions to fundraising campaigns and fully customizable multi-step checkouts.

1. **Multi-Step Checkout Builder** Create flexible multi-step checkout experiences with products, custom fields, content, images, discounts, fees, taxes, and Stripe payments.
2. **Standard Checkout** Accept one-time payments with a customizable product name, amount, and currency.
3. **Subscription Checkout** Accept recurring subscription payments with a simple and modern checkout experience. 
4. **Advanced Checkout** Combine one-time & subscription payments in a single flexible checkout with support for different pricing options.
5. **Campaign Checkout** Create fundraising campaigns with a frontend progress display showing how much has already been collected.  
6. **Subscription Button** Add a simple button for recurring monthly or yearly payments via a Stripe-hosted checkout page.

== Sell Products & Accept Donations in One Checkout ==

The **Checkout Builder** combines eCommerce and fundraising in one flexible Stripe checkout experience. Sell products and give customers the option to add a donation — all within the same multi-step checkout.

Create your checkout with an intuitive drag-and-drop interface and combine products, donation amounts, custom fields, images, text, discounts, fees, taxes, and Stripe payments exactly the way you need.

Whether you're a nonprofit selling merchandise, a charity offering supporter products, a creator selling digital products, a coach offering programs or services, or a business that wants to collect optional contributions alongside purchases, the Checkout Builder gives you the flexibility to handle both product sales and donations in a single checkout flow.

Think of it as a lightweight **mini shop** that lets you start selling quickly without setting up or maintaining a complete eCommerce system. Create your checkout, add your products or services, and start accepting payments with Stripe.  

No WooCommerce required.
  
== Supported Payment Methods & Currencies ==

Easy Stripe Payments & Donations supports all payment methods offered by Stripe, as well as all currencies available through Stripe.
You can easily enable or disable payment methods directly from your Stripe Dashboard, and they will automatically appear in the checkout on your website — no additional configuration required.

**Popular Stripe Payment Methods Supported**

**Credit & debit cards** (Visa, MasterCard, American Express, Discover, etc.), **Apple Pay**, **Google Pay**, **Klarna**, **PayPal via Stripe** (if enabled in your Stripe account), **SEPA Direct Debit**, **Bancontact**, **iDEAL**, **Sofort**, **EPS**, **Giropay**, **Przelewy24 (P24)**, **BLIK**, **Afterpay / Clearpay**, **Alipay**, **WeChat Pay**, **Revolut Pay**, **OXXO**, **Pix**, **Amazon Pay**, **Affirm**, **Zip**, **Link by Stripe**, **MobilePay**, **Vipps Payments**, **Satispay**, **Bizum**

**Crypto (Web3 & Stablecoin support)** – Includes USDC payouts and Stripe-powered crypto onramp integrations for supported platforms and regions.
 
**Common Currencies Supported**

Easy Stripe Payments & Donations accepts all currencies supported by Stripe, including major global currencies such as:

**USD** – United States Dollar
**EUR** – Euro
**GBP** – British Pound
**AUD** – Australian Dollar
**CAD** – Canadian Dollar
**CHF** – Swiss Franc
**JPY** – Japanese Yen
**SEK** – Swedish Krona
**NOK** – Norwegian Krone
**DKK** – Danish Krone
**NZD** – New Zealand Dollar
**SGD** – Singapore Dollar
**AED** - United Arab Emirates Dirham
**BRL** - Brazilian Real
**MXN** - Mexican Peso
**RON** - Romanian Leu 
**RUB** - Russian Ruble
**TRY** - Turkish Lira

Stripe automatically handles currency conversion and processing according to your account settings.
 
Other features include:

- Shortcode-based checkout button embedding
- Compatible with most themes and page builders
- Lightweight and privacy-conscious (no tracking or bloat)

Premium features (available via a separate service):

- Domain-based license activation
- Priority support
- Stripe metadata (e.g. campaign name, custom user data)
- Multiple Stripe checkouts and multiple Stripe subscription payments

Note: This plugin requires a Stripe account.

== Installation == 

1. Upload the plugin folder to `/wp-content/plugins/`.
2. Activate via the “Plugins” menu in WordPress.
3. Go to **Stripe Payments > Settings** in your admin dashboard.
4. Click the **Connect with Stripe** button (Live or Test) to securely connect your Stripe account.
5. Create payment forms for one-time payments, campaigns, or subscriptions using the intuitive form builder.
6. Use shortcodes to place payment buttons or forms wherever needed on your site.

== Standalone Stripe Payment Solution — No WooCommerce Required ==

Easy Stripe Payments & Donations works completely standalone and does not require WooCommerce or any other eCommerce framework.  
The plugin is designed for simple, fast, and reliable Stripe payments in WordPress without the overhead of a full shop system.

Benefits of a standalone payment plugin include:

- Lightweight and fast performance without unnecessary dependencies  
- Simple setup with no products, carts, or checkout pages required  
- Lower maintenance and fewer compatibility issues  
- Better performance for landing pages, donations, and service payments  
- Full focus on Stripe payments without eCommerce complexity  

This makes Easy Stripe Payments & Donations ideal for websites that need Stripe payments without running a full online store.
  
== External services ==
   
This plugin relies on external services to check premium membership status and to securely process payments via Stripe.  
All external connections are necessary for the plugin to provide its full functionality, and users sensitive data is handled securely according to the respective service’s privacy policies.

=== EcoSys365 API ===

This plugin connects to the external EcoSys365 API service (https://api.ecosys365.com).  
The connection is required in order to check whether the current domain has a valid premium membership status.

- Data sent: the domain name of the WordPress installation (no user or visitor personal data).  
- Purpose: to confirm whether the domain is marked as "premium", so premium features can be enabled or disabled.  
- Service provider: EcoSys 365 Solutions LLC  
  - Terms of Service: https://ecosys365.com/terms  
  - Privacy Policy: https://ecosys365.com/privacy

=== Domain Registration Service ===

This plugin also connects to the external domain registration service www.payments-and-donations.com.
The connection is used when a site administrator registers their domain for premium membership activation.

- Data sent: the domain name of the WordPress installation (no personal data from users or visitors).
- Purpose: to register the current domain for premium membership.
- Service provider: Payments and Donations (https://www.payments-and-donations.com)
  - Terms of Service: https://www.payments-and-donations.com/terms-conditions
  - Privacy Policy: https://www.payments-and-donations.com/privacy-policy

=== Stripe JS Library ===
  
The plugin loads the official Stripe JavaScript library from https://js.stripe.com/v3.  
This is required to securely handle payment forms and communication with Stripe’s payment gateway.

- Data sent: the library may collect payment-related information entered by users during checkout (e.g., card details), which is sent directly to Stripe’s servers and not processed or stored by this plugin.  
- Purpose: to enable secure payment processing via Stripe.  
- Service provider: Stripe  
  - Terms of Service: https://stripe.com/legal  
  - Privacy Policy: https://stripe.com/privacy

=== Stripe API (via PHP SDK) ===
  
This plugin uses the official Stripe PHP SDK to communicate with the Stripe API (https://api.stripe.com).  
These requests are required to manage payments, subscriptions, and products in the WordPress Dashboard, as well as to enable Stripe Checkout for end users on the frontend.

- Data sent: payment-related details such as product information, subscription data, and customer details that are required for processing payments.  
  Sensitive payment information (e.g., credit card numbers) is sent directly to Stripe and never stored by this plugin or on the WordPress site.  
- Purpose: to process payments, create subscriptions, and manage related resources in Stripe.  
- Service provider: Stripe  
  - Terms of Service: https://stripe.com/legal  
  - Privacy Policy: https://stripe.com/privacy
  
=== Open Source & Development ===

The development of this plugin takes place on GitHub. You can find the full source code here: 
https://github.com/EcoSys-365/easy-stripe-payments
 
== Frequently Asked Questions ==

= Can I track donations for campaigns? =  
Yes, the Campaign Checkout mode shows the current collected total on the frontend using a shortcode. The payments are also displayed in the WordPress dashboard and stored in a separate WordPress database table.

= Can I accept recurring payments? =  
Yes, using the **Stripe Subscription Button**, **Subscription Checkout**, or the **Advanced Checkout**, which all integrate with Stripe’s recurring billing system for recurring payments.

= Are there any trial or locked features? =  
No. All code in this plugin is fully usable. Premium features are provided via a separate extension in compliance with WordPress.org guidelines.

= Do you charge any Transaction Fees? =
Easy Stripe Payments & Donations is free to use, with no monthly fees or hidden costs. A small platform fee of 1.8% applies to each transaction. Stripe automatically deducts this fee from the payment.

= Does this plugin store credit card data? =  
No. All payment information is securely handled by Stripe.

= Which currencies are supported? =
The plugin supports all currencies supported by your Stripe account. Please note that your connected bank account must also be compatible with the currency. These are the supported currencies: USD, EUR, GBP, CNY, HKD, JPY, CHF, CAD, AUD, SGD, AED, AFN, ALL, AMD, ANG, AOA, ARS, AWG, AZN, BAM, BBD, BDT, BGN, BHD, BIF, BMD, BND, BOB, BRL, BSD, BTN, BWP, BYN, BZD, CDF, CLP, COP, CRC, CUP, CVE, CZK, DJF, DKK, DOP, DZD, EGP, ERN, ETB, FJD, FKP, GEL, GHS, GIP, GMD, GNF, GTQ, GYD, HNL, HRK, HTG, HUF, IDR, ILS, INR, IQD, IRR, ISK, JMD, KES, KGS, KHR, KMF, KRW, KWD, KYD, KZT, LAK, LBP, LKR, LRD, LSL, LTL, LVL, LYD, MAD, MDL, MGA, MKD, MMK, MNT, MOP, MRU, MUR, MVR, MWK, MXN, MYR, MZN, NAD, NGN, NIO, NOK, NPR, NZD, OMR, PAB, PEN, PGK, PHP, PKR, PLN, PYG, QAR, RON, RSD, RUB, RWF, SAR, SBD, SCR, SDG, SEK, SHP, SLL, SOS, SRD, SSP, STN, SYP, SZL, THB, TJS, TMT, TND, TOP, TRY, TTD, TWD, TZS, UAH, UGX, UYU, UZS, VEF, VND, VUV, WST, XAF, XCD, XOF, YER, ZAR

= Which payment methods does this plugin support? =
This plugin supports all payment methods that Stripe currently provides. The following payment methods are supported:
ACH Direct Debit, ACH Credit Transfer, Affirm, Afterpay/Clearpay, Alipay, Alma, Amazon Pay, American Express, Apple Pay, Bacs Direct Debit, Bancontact, Bank Transfers, BECS Direct Debit, Billie, BLIK, Boleto, Canadian Pre-authorized Debits (PADs), Capchase Pay, Cartes Bancaires, Cash App Pay, Cash-based Vouchers, China UnionPay, Click to Pay, Diners Club, Discover, EPS, FPX, Giropay, Google Pay, GrabPay, iDEAL, Interac, Japan Bank Transfer (Furikomi), JCB, Kakao Pay, Klarna, Konbini, Kriya, Link, Maestro, Mastercard, MB WAY, Mexico Bank Transfer (SPEI), MobilePay, Mondu, Multibanco, Naver Pay, OXXO, P24 (Przelewy24), Pay by Bank, PayCo, PayNow, PayPal, PayTo, Pix, PromptPay, Revolut Pay, Samsung Pay, Satispay, Scalapay, SEPA Direct Debit, SEPA Bank Transfer, SeQura, Sofort, South Korean Cards, Stablecoins (USDC/USDT), Sunbit, Swish, TWINT, UK Bank Transfer, USD Bank Transfer, Visa, WeChat Pay, Zip.

== Changelog ==

= 1.5.4 =
* Updated the plugin settings page.
* Updated the plugin documentation in readme.txt and on the Help & FAQ page.

= 1.5.3 =
* Fixed duplicate full name and email fields in Standard Checkout. The Stripe Payment Element now uses the details entered in the plugin’s form for payment methods such as iDEAL | Wero and Przelewy24 (P24).
 
= 1.5.2 =
* Advanced Checkout: Fixed a theme styling conflict so the One-Time and Subscription options use the configured checkout color when selected or hovered.
* Multi-Step Checkout: Centered the plus and minus symbols on the product quantity buttons and made them black for better visibility.
* Admin Preview: Fixed a layout issue that could cause the preview heading to overlap the form selection dropdown.

= 1.5.1 =
* Updated the Stripe PHP library from v21.3.1 to v23.1.0.
* Verified plugin compatibility with WordPress 7.2, including successful test payments.

= 1.5.0 =
* Documentation: Added a video tutorial to the WordPress.org plugin page covering plugin installation, Stripe account connection, and payment form setup.

= 1.4.9 =
* Documentation: Added a new FAQ clarifying Stripe processing fees and platform transaction fees.

= 1.4.8 =
* Updated the readme.txt documentation for improved clarity. No functional changes.

= 1.4.7 =
* Improvement: Updated variable naming in the Help & FAQ section to comply with WordPress coding standards and eliminate Plugin Check warnings. No functional changes.

= 1.4.6 =
* Replaced PHP `parse_url()` with the WordPress-recommended `wp_parse_url()` function for improved compatibility and coding standards compliance.

= 1.4.5 =
* Updated Stripe PHP library from v20.2.0 to v21.3.1.
* Updated minimum PHP requirement to PHP 7.4.
* Improved compatibility with the latest Stripe API and SDK updates.

= 1.4.4 =
* Updated WordPress compatibility to version 7.1.
* Verified compatibility with WordPress 7.1.

= 1.4.3 =
* Tested and confirmed compatibility with WordPress 7.1.

= 1.4.2 =
* Added a new screenshot showcasing the Multi-Step Checkout Builder.
* Improved the WordPress.org plugin presentation with a complete checkout example combining products, donations, custom fields, and Stripe payments.
* Updated plugin documentation and assets.

= 1.4.1 =
* Fixed a PHP fatal error that could occur when sending confirmation emails after a successful payment.
* Fixed "Cannot modify header information" warnings after successful payments.
* Improved payment return handling to ensure better compatibility with the WordPress request lifecycle.
* Improved reliability of post-payment processing and redirects.

= 1.4.0 =
* The new React-powered `Checkout Builder` gives you far more flexibility and customization options than ever before. Build modern, multi-step checkout experiences with an intuitive drag-and-drop interface and create payment forms tailored to your needs.
* Improved the design and layout of payment form tables in the WordPress admin dashboard.
* Enhanced table styling for better readability and user experience.
* Refinements and visual improvements across the payment forms management screen.
* Improved plugin navigation and overall admin user experience.
* Enhanced navigation flow for easier access to plugin features and settings.
* Refactored the plugin's admin navigation for improved maintainability and consistency.
* Simplified submenu page rendering and reduced duplicate code. 
* Removed all `PHP session usage` from the plugin to improve compatibility with WordPress themes and server environments. Stripe payment verification now relies entirely on secure `Stripe API validation` instead of PHP sessions.
* Added new plugin assets and images.
* Updated the readme.txt file.

= 1.3.16 =
* Updated Help & FAQ tab content.
* Removed the `Setup` tab from the plugin.
* Removed the Setup link from the Plugins page.
* Improved wording in the Premium tab.

= 1.3.15 =
* Added new demo package images for the Standard Checkout example.

= 1.3.14 =
* Improved Stripe Checkout by sending billing and shipping address data only when the corresponding fields are available and populated.
* Fixed an issue where empty address values could cause payment method errors with certain Stripe payment methods such as `Alipay`.
* Improved compatibility with payment methods that have different `billing & shipping` information requirements.

= 1.3.13 =
* Added Country field support to checkout forms.
* Added shipping address support for Stripe PaymentIntents.
* Improved compatibility with `Affirm payments` by providing the required billing and shipping information.
* Added a dedicated Country field template with ISO 3166-1 alpha-2 country codes.
* Improved payment method compatibility and checkout data handling.

= 1.3.12 =
* Maintenance release.
* General repository and release process improvements.

= 1.3.11 =
* Improved Welcome page behavior by displaying the `Load Stripe Data` button only when a Stripe account is connected.
* Prevented errors that could occur on fresh plugin installations before a Stripe connection is established.
* Updated the plugin documentation and readme.txt for improved clarity and guidance.
* Minor admin UI improvements and stability enhancements.

= 1.3.10 =
* Updated Stripe PHP Library from v19.4.0 to v20.2.0.
* Improved compatibility with the latest Stripe API features and platform updates.
* General maintenance and dependency updates.
* Performance and stability improvements.

= 1.3.9 =
* Successfully tested with WordPress 7.0.
* Fix rsync deployment configuration for WordPress.org release.

= 1.3.8 =
* Successfully tested with WordPress 7.0.
* Improved the GitHub deployment workflow for more stable WordPress.org releases.

= 1.3.7 =
* Successfully tested with WordPress 7.0.
* Minor deployment workflow improvements.

= 1.3.6 =
* Introduced a new `Live Demos` section in the Payment Forms tab, allowing users to quickly explore the Stripe Checkout demo environment at `https://demo.ecosys365.com`
* Removed the payout charts from the Welcome tab in the admin dashboard.
* Deleted unused chart-related files (`chart.js` and `espd-backend-chart.js`) as part of the cleanup and optimization process.
* Added local payment statistics to the Welcome tab for faster dashboard loading without requiring Stripe API requests.
* Introduced database-based metrics such as Total Payments and Total Revenue grouped by currency.
* Improved admin dashboard performance by reducing unnecessary Stripe API calls.
* Added a new `Open Source & Development` section to the readme documentation, including the official GitHub repository link for source code access and development transparency.
* Full compatibility testing completed for WordPress 7.0.

= 1.3.5 =
* Improved Stripe Checkout UI stability during loading to prevent layout shifting and jumping effects.
* Updated and improved the FAQ section in the readme documentation for better clarity and user guidance.
* Expanded the Help tab documentation with additional guidance for Stripe Connect Live/Test mode handling and active configuration verification.
* Added official Live Demo integration for the WordPress.org plugin repository.
* Added the official Live Demo link to the plugin readme.txt for improved visibility and easier access to interactive checkout demos.

= 1.3.4 =
* Added brand new Advanced Checkout mode combining one-time and subscription payments.
* Improved compatibility for future switching between one-time and subscription checkout modes.
* Optimized Stripe Checkout lifecycle. 
* Stripe Payment Element is now properly destroyed `destroy()` before re-initialization to prevent duplicate mounts. 
* More stable initialization of the Checkout on repeated loads. 
* Support separate REST API endpoints for one-time and subscription checkouts.
* Improved architecture for multi-mode checkout handling.
* Enhanced overall checkout flexibility and user experience.
* Added loading state to Stripe checkout: Payment button disabled until form fully loads.
* Introduce Stripe-like shimmer loading animation in checkout, replacing the previous spinner.
* Fixed an issue where the Subscription Checkout language setting was not loaded correctly. It is now properly retrieved from the database.
* Implemented a `Clean Stats Layout` in the Welcome tab for a clearer and more structured dashboard experience. 
* Temporarily disabled payout chart on the Welcome tab in the admin dashboard while working on improvements.
* Updated the plugin documentation.

= 1.3.3 =
* Fixed a PHP deprecated warning when decoding JSON metadata by ensuring a valid string is passed to json_decode().
* Fixed an issue where empty metadata fields were being sent to Stripe; now only non-empty values are included.
* Added the Checkout Form ID as metadata to both Stripe Customer and Subscription for improved tracking.
* Updated and improved the plugin documentation in the readme file.  

= 1.3.2 =
* Added a brand new checkout form for subscription payments (Subscription Checkout).
* Automatically adds three new fields to the espad_forms database table.
* Added a database version constant and upgrade check to the main plugin file.
* Redesigned admin navigation tabs for a cleaner and more modern look.
* Implemented a new shortcode helper box in the Preview tab for easier integration.
* Payment button labels can now be customized individually across all checkout modes.

= 1.3.1 =
* Improved frontend styling of the checkout form for a cleaner and more consistent user experience.
* Enhanced the Setup tab to provide clearer guidance and structure for Stripe connection options.

= 1.3.0 =
* Added Stripe Connect as a new connection option, enabling support for platform-based payments and additional checkout flows.
* Improved security by preventing Stripe Checkout forms from being accessed via search results, excerpts, or direct unintended queries.
* Updated assets and refined the FAQ section for improved clarity and usability.
* Applied various design improvements across the plugin for a more polished user experience.
* General updates and improvements to the readme.txt documentation.

= 1.2.1 =
* Updated the Stripe PHP library to version 19.4 to ensure compatibility with the latest Stripe API features, improvements, and security updates.

= 1.2.0 =
* Secured output in the backend by escaping the selected form ID using `esc_html()` to prevent potential XSS vulnerabilities and satisfy WordPress coding standards.

= 1.1.1 =
* Fixed an issue where input field colors and the donation progress bar color were not displayed correctly in the checkout form.
* Resolved a JavaScript error in the WordPress dashboard by safely checking for the export CSV button before accessing it.
* Fixed PHP notices introduced in WordPress 6.9.1 caused by unregistered script dependencies (Chart.js and DataTables) in the admin area.
* Improved script loading order and dependency registration for better compatibility with newer WordPress versions.

= 1.1.0 =
* Expanded the FAQ section to clearly document which Stripe payment methods are supported.
* Improved readme.txt clarity and structure.

= 1.0.9 =
* Improved the admin preview page by allowing users to copy the shortcode of the selected payment form directly.
* Updated and refined the readme.txt documentation.
* No changes to payment processing or plugin core functionality.

= 1.0.8 =
* Updated readme.txt to include more supported payment methods and currencies.
* Updated plugin assets by replacing images in the assets folder.
* No changes to plugin functionality.

= 1.0.7 =
* Replaced session-based payment validation with secure Stripe Payment Intent verification.
* Improved compatibility with caching plugins, CDNs, and Cloudflare setups.
* Enhanced payment reliability by validating each transaction directly against Stripe.

= 1.0.6 =
* Fixed an issue where the payment form was displayed incorrectly on mobile devices.

= 1.0.5 =
* Updated and refined the readme.txt documentation.
* Updated plugin assets (images) for improved presentation.

= 1.0.4 =
* Tested up to WordPress 6.9 to ensure full compatibility.
* Updated and improved the readme.txt file (added supported payment methods, currencies, and general documentation enhancements).

= 1.0.3 =
* Updating readme and assets

= 1.0.2 =
* Documentation update
* No changes to plugin functionality

= 1.0.1 =
* Documentation update: improvements and clarifications in readme.txt
* No changes to plugin functionality
 
= 1.0.0 =
* Initial release of Easy Stripe Payments
* Standard Checkout for one-time payments
* Campaign Checkout with frontend donation total
* Stripe Subscription Button for recurring payments
 
== Upgrade Notice ==

= 1.5.4 =
This release includes updates to the plugin settings page and documentation.

= 1.5.3 =
Update to prevent donors and customers from having to enter their name or email address twice in Standard Checkout.

= 1.5.2 =
Fixes Advanced Checkout option styling, Multi-Step Checkout quantity buttons, and the overlapping form dropdown in the admin Preview tab.
 
= 1.5.1 =
Updates the Stripe PHP library to v23.1.0 and includes compatibility testing with WordPress 7.2. Requires PHP 7.4 or later.

= 1.5.0 =
A new quick-start video on the plugin page walks you through setting up Easy Stripe Payments & Donations.

= 1.4.9 =
Documentation update: Clarified transaction fees for Standard Checkout, Subscription Button, and Stripe Connect checkout forms.

= 1.4.8 =
Documentation-only update. No changes to plugin functionality.

= 1.4.7 =
Code quality improvement to ensure compliance with WordPress coding standards. No functional changes were required.

= 1.4.6 =
Code quality and compatibility update. Replaced `parse_url()` with the WordPress-recommended `wp_parse_url()` function. No functional changes.

= 1.4.5 =
Updated Stripe PHP library to v21.3.1 and raised the minimum PHP requirement to PHP 7.4. Please ensure your server is running PHP 7.4 or later before updating.

= 1.4.4 =
Updated and tested for compatibility with WordPress 7.1.

= 1.4.3 =
Compatibility confirmed with WordPress 7.1. No functional changes were required.

= 1.4.2 =
Documentation and asset update showcasing the Multi-Step Checkout Builder with products, donations, custom fields, and Stripe payments. 

= 1.4.1 =
Recommended update that improves payment return handling and fixes email notification and redirect-related PHP errors.

= 1.4.0 =
New React-powered Checkout Builder with flexible multi-step checkouts, improved admin navigation, and better compatibility.

= 1.3.16 =
Improved the plugin interface by removing the Setup section and refining the Help and FAQ and Premium tab content.

= 1.3.15 =
Added new demo package images for the Standard Checkout example.

= 1.3.14 = 
Improved compatibility with Stripe payment methods by preventing empty billing and shipping address fields from being sent during checkout.

= 1.3.13 =
Improved checkout address handling by adding Country field support and shipping address data for better compatibility with Affirm and other Stripe payment methods.

= 1.3.12 =
Maintenance release with general repository and release process improvements.

= 1.3.11 =
Improved Welcome page behavior by displaying the `Load Stripe Data` button only when Stripe is connected.

= 1.3.10 =
Updated to Stripe PHP Library v20.2.0 for improved compatibility with the latest Stripe platform, API enhancements, and future Stripe features.

= 1.3.9 =
Fix rsync deployment configuration for WordPress.org release.

= 1.3.8 =
Test WordPress 7.0 compatibility and improve deployment workflow

= 1.3.7 =
Improved deployment workflow stability and successfully tested compatibility with WordPress 7.0.

= 1.3.6 =
Improved admin dashboard performance with local payment statistics, added a new `Live Demos` section, introduced an `Open Source & Development` section with the official GitHub repository link, and successfully tested compatibility with WordPress 7.0.

= 1.3.5 =
Improved Stripe Checkout UI stability, enhanced Help and FAQ documentation, and added official Live Demo integration for the WordPress.org repository.

= 1.3.4 =
Introducing the brand new Advanced Checkout mode with support for one-time and subscription payments, plus major Stripe Checkout improvements and enhanced checkout stability.

= 1.3.3 = 
This update improves Stripe metadata handling and fixes a PHP deprecation warning. Updating is recommended to ensure clean metadata and better tracking of Checkout Form IDs.

= 1.3.2 =
Introduces a brand new Subscription Checkout, UI improvements, and enhanced payment button label customization.

= 1.3.1 =
Includes UI improvements for the checkout form and clearer Stripe connection setup. Recommended for a smoother user experience.
 
= 1.3.0 =
Major update: Introduces Stripe Connect support along with security improvements for checkout forms and various UI enhancements. We recommend updating to benefit from new features, improved protection, and overall stability.

= 1.2.1 =
Stripe library update: The plugin now uses Stripe PHP 19.4. This update includes the latest improvements, bug fixes, and security enhancements from Stripe. We recommend updating to ensure continued compatibility and stability.

= 1.2.0 =
Security improvement: The backend now safely escapes the selected form ID using `esc_html()`. This fixes a warning from the WordPress Plugin Checker and prevents potential XSS issues.

= 1.1.1 =
Bugfix release: Fixes admin JavaScript errors, resolves WordPress 6.9.1 script dependency notices, and corrects styling issues in the checkout form.
 
= 1.1.0 =
Documentation update: Clarified supported Stripe payment methods.

= 1.0.9 =
Improves usability in the admin preview page by adding a direct shortcode copy option and includes documentation updates. No changes to payment functionality.

= 1.0.8 =
This update adds more supported payment methods and currencies to the documentation and refreshes plugin images. No functional changes.

= 1.0.7 =
Improves payment security and reliability by replacing session-based validation with direct Stripe Payment Intent verification. 
 
= 1.0.6 =
Fixes a mobile display issue with the payment form. Recommended update for users accepting payments on smartphones.

= 1.0.5 =
This update includes documentation refinements and updated plugin assets. No functional changes.
 
= 1.0.4 =
This update ensures full compatibility with WordPress 6.9 and includes important documentation improvements.

= 1.0.3 =
Updated readme and plugin assets for clarity and presentation improvements.

= 1.0.2 =
Updated documentation for clarity. Plugin functionality remains unchanged.

= 1.0.1 =
Updated documentation for clarity and additional instructions. Plugin functionality remains unchanged.

= 1.0.0 =
Initial stable release with support for one-time payments, recurring payments, campaigns and Stripe subscriptions.

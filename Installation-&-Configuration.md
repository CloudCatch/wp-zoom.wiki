## Note
Plugin is currently pending submission to the WordPress public repository. Until this happens the plugin installation is done manually

## Installation and activation
1. Clone the repository into your WordPress installation /wp-content/plugins directory
2. `cd` into the cloned repository directory and install composer packages: `composer install`
3. Login to WordPress admin dashboard and activate the plugin: `Plugins > Zoom for WordPress > Activate`
4. Install and configure `WooCommerce` plugin: `Plugins > Add New > Search for 'WooCommerce' > Install > Activate`

## Configuration
1. Navigate in WordPress dashboard to `WooCommerce > Settings > Integrations > Zoom`
2. Click the blue "Authorize with Zoom" button
3. Proceed to login to Zoom, followed by approving Zoom for WordPress to connect with your WordPress site

## Using the plugin
WooCommerce products now support the ability to associate webinars to them. When webinar(s) are attached to a product, depending on the type of webinar (one-time, recurring), the date and time will display on the frontend when viewing a product. If a recurring webinar, user will be able to select which date and time they would like to attend and register for. After a user adds the product to cart and completes checkout, they will automatically be added as a registrant for the webinar

## Uninstalling the Zoom for WordPress plugin
1. Navigate in WordPress dashboard to `Plugins > Zoom for WordPress > Deactivate`
2. Login to Zoom.us and navigate to the Zoom App Marketplace
3. Click Manage > Installed Apps or search for **Zoom for WordPress**
4. Click the **Zoom for WordPress** app
5. Click **Uninstall**
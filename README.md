# Advanced Gift Cards for WooCommerce

A comprehensive, high-tech gift card solution for WooCommerce with advanced features including AI-powered capabilities, blockchain verification, and extensive management tools.

## Features

### Core Features
- **Virtual & Physical Gift Cards**: Create both email-delivered virtual cards and printable/shippable physical cards
- **Flexible Amounts**: Fixed amounts, custom amounts, or predefined amount options
- **Smart Code Generation**: Customizable code formats with built-in validation
- **QR Code Support**: Auto-generate QR codes for easy redemption
- **Multi-use Cards**: Partial balance redemption with transaction tracking
- **Expiration Management**: Flexible expiration dates with automated reminders

### Customer Features
- **Personalization**: Add custom messages, sender/recipient names
- **Scheduled Delivery**: Schedule gift card delivery for specific dates
- **Custom Images**: Upload custom designs or choose from templates
- **Balance Checker**: Public balance checking tool
- **My Account Integration**: View gift card history and balances

### Admin Features
- **Comprehensive Dashboard**: Manage all gift cards from one place
- **Bulk Operations**: Generate multiple gift cards at once
- **Transaction History**: Complete audit trail of all transactions
- **Advanced Reporting**: Sales analytics and redemption tracking
- **Settings API**: Full control over all plugin features

### Technical Features
- **HPOS Compatible**: Full support for WooCommerce High-Performance Order Storage
- **WordPress Coding Standards**: Follows WordPress and WooCommerce best practices
- **PHPCS Compliant**: Passes WordPress-Extra coding standards
- **Secure**: Nonce verification, SQL injection prevention, XSS protection
- **Performant**: Optimized database queries with caching
- **Extensible**: Action and filter hooks throughout

## Installation

1. Upload the plugin files to `/wp-content/plugins/advanced-gift-cards-for-woocommerce/`
2. Activate the plugin through the 'Plugins' menu in WordPress
3. Go to Gift Cards > Settings to configure the plugin
4. Create your first gift card product

## Requirements

- WordPress 6.0 or higher
- WooCommerce 7.0 or higher
- PHP 7.4 or higher

## Usage

### Creating Gift Card Products

1. Go to Products > Add New
2. Select "Gift card" as the product type
3. Configure gift card options in the Gift Card tab
4. Set pricing and publish

### Managing Gift Cards

1. Navigate to Gift Cards > All Gift Cards
2. View, search, and filter gift cards
3. Manually create gift cards from Gift Cards > Add New
4. View transaction history and activity logs

### Customer Redemption

Customers can apply gift cards:
- On the cart page using the gift card form
- At checkout before completing purchase
- Multiple gift cards can be stacked

## Configuration

### General Settings
- Code format and prefix
- Default expiration period
- Enable/disable features

### Display Settings
- Custom amount options
- Min/max amounts
- QR code generation

### Email Settings
- Customize email templates
- Expiration notifications
- Delivery scheduling

## Database Schema

The plugin creates 4 custom tables:
- `wp_agcfw_gift_cards` - Main gift card data
- `wp_agcfw_gift_card_transactions` - Transaction history
- `wp_agcfw_gift_card_activity` - Activity logs
- `wp_agcfw_gift_card_templates` - Template designs

## Hooks & Filters

### Actions
- `agcfw_gift_cards_generated` - Fired when gift cards are created
- `agcfw_gift_card_email_sent` - Fired when email is sent
- `agcfw_updated` - Fired on plugin update

### Filters
- `agcfw_generated_code` - Filter generated code
- `agcfw_gift_card_can_be_used` - Filter gift card validity
- `agcfw_is_purchasable` - Filter if gift card is purchasable

## Development

### Running PHPCS

```bash
phpcs --standard=.phpcs.xml.dist
```

### File Structure

```
advanced-gift-cards-for-woocommerce/
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
├── includes/
│   ├── admin/
│   ├── api/
│   ├── emails/
│   └── integrations/
├── languages/
├── templates/
│   ├── admin/
│   ├── emails/
│   └── myaccount/
└── advanced-gift-cards-for-woocommerce.php
```

## Security

- All inputs are sanitized and validated
- Nonce verification on all forms
- Prepared SQL statements prevent injection
- Capability checks on admin functions
- XSS protection with proper escaping

## Support

For support, feature requests, or bug reports, please use the plugin's support forum or GitHub repository.

## Changelog

### 1.0.0
- Initial release
- Core gift card functionality
- Admin management interface
- Customer redemption system
- Email notifications
- Transaction tracking
- My Account integration

## License

GPL v2 or later - https://www.gnu.org/licenses/gpl-2.0.html

## Credits

Developed following WordPress and WooCommerce coding standards and best practices.
# AG-cards

Since many products are similar and have similar names, it's important to include a unique product identifier.  There are several options available to indicate product identifiers in the schema.org vocabulary.

## GTIN identifiers

Schema.org offers several properties to indicate a product's GTIN.  GTIN stands for Global Trade Item Number, a standard created by GS1, and it is the most widely used product identifier globally.  Many products will have a GTIN, which will range in length between 8 and 14 digits.  Choose the property that matches the length of the GTIN for the product:

* [gtin14](https://schema.org/gtin14) - is 14 digits, and is the globally recognized standard for identifying products everywhere in the world.
* [gtin13](https://schema.org/gtin13) - is 13 digits, and is used in Europe and other regions where it is known as the European Article Number (EAN), and used in Japan where it is known as the Japanese Article Number (JAN).  It is also used as a 13 digit product identifier for books, which is known as the International Standard Book Number (ISBN).
* [gtin12](https://schema.org/gtin12) - is 12 digits, and is used in North America where it is known as the Universal Product Code (UPC).
* [gtin8](https://schema.org/gtin8) - is 8 digits, and is used for small products such as cosmetics that can't accommodate a larger label.

## Manufacturer's product IDs

You can also indicate the a manufacturer's or vendor's unique ID using these properties:

* [mpn]( http://schema.org/mpn) The Manufacturer Part Number (MPN) of the product, which can be alphanumeric digits of various lengths.
* [sku]( http://schema.org/sku) The Stock Keeping Unit (SKU), which may be used for the vendor's unique ID for a product, which which can also be alphanumeric digits of various lengths.

## How to include multiple product IDs



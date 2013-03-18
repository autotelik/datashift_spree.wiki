
# Spree Product Assembly

https://github.com/spree/spree-product-assembly

*  Assign Parts to a Product

```ruby
Spree::Variant.where( :is_master => true).where( "sku like 'spanner_%'").each {|v|  Spree::Product.find_by_name("Bag of spanners").parts << v }

 ```


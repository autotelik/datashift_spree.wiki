## Spree Product Assembly

https://github.com/spree/spree-product-assembly

*  Assign Parts to a Product

```ruby
 Spree::Variant.active.where("spree_variants.sku like 'spanner_%'").each {|v|  Spree::Product.active.find_by_name("Bag of spanners").parts << v }

 ```


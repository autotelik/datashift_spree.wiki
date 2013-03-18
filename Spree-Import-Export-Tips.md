# Spree Product Assembly

https://github.com/spree/spree-product-assembly

1) Assign Parts to a Product

 Spree::Variant.where( :is_master => true).where( "sku like 'DAN%'").each {|v|  Spree::Product.find_by_name("eople Jesus Met Set").parts << v }


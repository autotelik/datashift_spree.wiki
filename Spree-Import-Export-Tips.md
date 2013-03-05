
# Spree Product Assembly

1) Assign Parts to a Product

 Spree::Variant.where( :is_master => true).where( "sku like 'DAN%'").each {|v|  Spree::Product.find_by_name("Danial Set").parts << v }


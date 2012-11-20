## Paperclip Attachments with Spree::Digital

Create paperclip attachments and attach to a Model from files in a directory.

This is specifically for the use case where the paperclip attachments are stored in a class, such as Image, Icon, Asset, and this class has a relationship, such as belongs_to, with another class, such as Product, User, Document.
 
Each matching file is used to create an instance of the paperclip attachment, given by :attachment_klass.
    
The class with the relationship, can be specified via :attach_to_klass

Examples 
    
    Owner has_many pdfs and mp3 files as Digitals 
        :attachment_klass = Digital and :attach_to_klass = Owner

    User has a single Image used as an avatar
         :attachment_klass = Image and :attach_to_klass = User
    
The file name is used to lookup the instance of :attach_to_klass to assign the new attachment to, via :attach_to_find_by_field

So say we have a file called smithj_avatar.gif, and we want to lookup Users by login 
    :attach_to_find_by_field = login

So internally the lookup will try 
     
    User.find_by_login 'smithj'

Once an instance of the ```:attach_to_klass``` found, the new attachment can be assigned to it.

The method, or attribute to assign the new attachment to, is given by ```:attach_to_field```    

Examples
    :attach_to_field => digitals  : Owner.digitals = attachment(Digital)

    :attach_to_field => avatar    : User.avatar = attachment(Image)

Applying this to Spree and loading Spree::Digitals we get

    datashift:paperclip:attach -g *.zip --input /some/path -a Spree::Digital -k Spree::Variant -f digitals -l sku

In this example, our  glob selects only zip files to process (with -g)

Our attachment class -i.e the paperclip object type is Spree::Digital

The owning or attach_to class is a Spree Variant, which we try to find based on the sku i.e filename must contain the sku somewhere within it.

If a Variant found with a matching SKU, we attach the SpreeDigtal to it via it 'digitals' association i.e we populate Variant.digitals with SpreeDigals

To test the bulk upload out, without actually changing the database, you can run the ```-d``` option to perform a dummy run - any changes are rolled back at the end.
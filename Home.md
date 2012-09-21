Welcome to the datashift_spree wiki

See the [datashift parent] (https://github.com/autotelik/datashift/wiki/Spree-facilities) project wiki for full details. This is an extension to datashift providng Spree specific extensions and support

To Use :

Add to bundle :

    ``` gem 'datashift_spree' ```

Create or edit a thor file in your Rails project and add following to your ```.thor``` file

```ruby
    require 'datashift_spree_helper'
    DataShift::SpreeHelper::load_commands
```
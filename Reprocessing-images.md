# Reprocessing image is very simple
Enter in your project rails console and execute.

```ruby
RailsAdminContentBuilder::ContentBuilderImage.all.each do |c|
  puts "Image #{c.image} in process..."  
  c.image.recreate_versions! if c.present?
  puts "Image #{c.image} processed..."
end  
```
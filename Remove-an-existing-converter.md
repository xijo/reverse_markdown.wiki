# Remove an existing converter

If you don't need a converter for a tag, simply remove it:

```ruby
ReverseMarkdown::Converters.unregister :div
ReverseMarkdown::Converters.unregister :table
```



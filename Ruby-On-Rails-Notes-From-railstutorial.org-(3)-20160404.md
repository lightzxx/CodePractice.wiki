```ruby
 attr_accessor :name, :email
```

This line create attribute accessors corresponding to a user's name and email address. This creates "getter" and "setter" methods that allow us to retrieve (get) and assign (set) @name and @email instance variables. In Rails, the principal importance of instance variables is that they are automatically available in the views.
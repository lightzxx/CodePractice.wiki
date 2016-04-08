**Active Record** allows us to impose such constraints using validations.

* presence
* length
* format
* uniqueness

Model validation are exactly the kind of features for which TDD is a perfect fit.

* Creating a Users controller 

`$ rails generate controller Users new`

* Making a model. In this case we generate a User model with name and email attributes.

`$ rails generate model User name:string email:string`

```ruby
class CreateUsers < ActiveRecord::Migration
  def change
    create_table :users do |t|
      t.string :name
      t.string :email

      t.timestamps null: false
    end
  end
end
```
`change`method determines the change to be made to the database.

* migrating up, using the rake command

`$ bundle exec rake db:migrate`

* If you want to undo, you can

`$ bundle exec rake db:rollback`

* The email index represents an update to our data modelling requirement, which is handled in Rails using migrations.

`$ rails generate migration add_index_to_users`

We will use `authenticate` method to sign registered users into our site.

`if Rails.env.development?` to restrict the debug information to the development environment, which is one of three environments defined by default in Rails.


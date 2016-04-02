```ruby

```
# Symbol
* symbol can not be changed at run time
* A Ruby symbol is a thing that has both a number (integer) representation and a string representation.
* The string representation is much more important and used much more often.
* The value of a Ruby symbol's string part is the name of the symbol, minus the leading colon.
* Multiple uses of the same symbol have the same object ID and are the same object.

> * A symbol is a label used to identify a piece of data



[The Ruby_Newbie Guide to Symbols](http://www.troubleshooters.com/codecorn/ruby/symbols.htm)

# require_relative
> We use require_relative for this because the location of the file we're loading is relative to th efile we're loading it from-- they're both in the same directory.

```ruby
array.uniq!
```
uniq happens in place

* Use arrays when the order matters
* use hashes when the label matters

```ruby
unless x 
  x=y
end

x||=y

if y
  x = y
else
  x = z
end

x = y || z
```

# Loop

```ruby
loop do 
 ...
end
```
* break=Terminate the whole loop
* next = Jump to the next loop
* redo = Redo this loop
* retry = Start the whole loop over

# Iterators

```ruby
1.upto(5) do |i|
  puts "Hello " + i.to_s
end
```
> `i` can be anything. It's just a local variable that I am going to use inside my loop to keep track.

```ruby
fruits = ['banana', 'apple', 'pear']
fruits.each do |fruit|
  puts fruit.capitalize
end
```

```ruby
fruits = ['banana', 'apple', 'pear']
fruits.each_with_index do |index,fruit|
  puts index
  puts fruit
end
puts fruits.inspect
```


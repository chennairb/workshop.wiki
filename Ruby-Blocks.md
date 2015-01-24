```ruby
def measure
  t1 = Time.new
  yield 1
  yield 2
  yield 3
  t2 = Time.new
  puts t2-t1
end
measure do |x|
  puts "this block got #{x}"
end
[5,6,7,8].each do |i|
  puts "got #{i}"
end
```
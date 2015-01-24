```
def measure
  t1 = Time.new
  yield 1
  yield 2
  yield 3
  t2 = Time.new
  puts t2-t1
end
# measure do |x|
#   puts "this block got #{x}"
# end
# [5,6,7,8].each do |i|
#   puts "got #{i}"
# end

def with_transaction
  begin
    puts "begin transaction"
    yield # run whatever code
    puts "commit transaction"
  rescue
    puts "rollback transaction"
  end
end

with_transaction do
  puts "execute query 1"
  put "calculate something"
  puts "execute query 2"
end

with_transaction do
  puts "execute query 3"
  puts "calculate something again"
  puts "execute query 4"
end
```

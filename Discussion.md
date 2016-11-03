# Discussion

## Benchmark and Algorithm

When the array has elements from 1 to 1000000, a benchmark score for each finding method by [bench.rb](https://github.com/kyoshidajp/find_num/blob/master/bench.rb) is the following.

```
                           user     system      total        real
find_by_subtraction    0.080000   0.010000   0.090000 (  0.089127)
find_by_array_sub      1.560000   0.070000   1.630000 (  1.673264)
find_by_each_compare   1.370000   0.070000   1.440000 (  1.514777)
find_by_c              0.020000   0.010000   0.030000 (  0.013712)
```

`find_by_subtraction` is a simple way. The sum of a picked up array subtracts from the sum of an original array. However, all of the array elements need to be number in this way. I came up with this idea at first when I read the specification.

`find_by_array_sub` is the most simple way by `Array#-`. But slow. I usually use this way, if array size is a few.

`find_by_each_compare` is a basic way. At first, I used `Array#find` as compare method like the following.

```ruby
  def find_by_each_compare
    Array(MIN_NUMBER..MAX_NUMBER).each do |n|
      found = @numbers.find {|m| n == m}.nil?
      return n if found
    end
  end
```

This way is too slow. I realized using hash when I see the [Array implementation](https://github.com/ruby/ruby/blob/trunk/array.c#L4116).

`find_by_c` is the most fastest way. Because of using compiler language C via [ffi](https://github.com/ffi/ffi) gem. This way can't respond to change specification easily and gray area as a Ruby program. Therefore, this way was turned down as `find` method in [num_finder.rb](https://github.com/kyoshidajp/find_num/blob/master/num_finder.rb).

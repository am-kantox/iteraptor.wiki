### [Q at SO](http://stackoverflow.com/questions/43407061/ruby-remove-hash-item-by-comparison-recursive)

> Let say I have 2 different hashes

```ruby
a = {
  :key1 => "hello 1",
  :key2 => {
    :key2b => {
      :key2bb => "hello 2b",          
    },
    :key2c => "hello 2a",
  },
  :key4 => "hello 4",
}

b = {
  :key1 => "world 1",
  :key2 => {
    :key2a => "world 2a",
    :key2b => {
      :key2ba => "world 2b",
      :key2bb => "world 2b",          
    },
    :key2c => "world 2a",
  },
  :key3 => "world 3",
  :key4 => "world 4",
}
```
> How can I process b to remove keys, recursively, that are missing from a? (Assuming that b already include all the keys from a).
> The desired output:

```ruby
b = {
  :key1 => "world 1",
  :key2 => {
    :key2b => {
      :key2bb => "world 2b",          
    },
    :key2c => "world 2a",
  },
  :key4 => "world 4",
}
```

---
### Answer

```ruby
keys = a.cada.to_a.map(&:first)
b.mapa { |parent, (k, v)| keys.include?(parent.to_s) ? [k, v] : nil }
#⇒ {
#    :key1 => "world 1",
#    :key2 => {
#      :key2b => {:key2bb => "world 2b"},
#      :key2c => "world 2a"
#    },
#    :key4=>"world 4"
# }
```
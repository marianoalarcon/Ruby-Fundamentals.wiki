(1..10).map {|x| x*2} 

### [2,4,6,8,10,12,14,16,18,20] 

puts case sample_reading
     when 0..100 then "below normal"
     when 101..150 then "normal"
     else "excessive"
     end

("aa".."ad").each {|v| puts v}
### aa ab ac ad
### Filters

* Array
* Bool
* Color / Colour
* Date
* Email
* Float
* URL
* Integer
* Json
* String
* UUID  [V1 & V4]
* Vector

### Aliases
all filters have a **post** and **get** aliases that use the php super global $_GET or $_POST.

### Debug info
the following can be called to get why a input has failed vaildation 
```getWhyFailed```

### Example Call
```
$input = new InputFilter();
$value = $input->getInteger("page",false,false,99,0); // Find a int from the GET value "page" that is in the range 0 to 99
if($value == null) {
     // handle what todo if no page is given here.
     return;
}
echo "The page number is:" . $value;
```

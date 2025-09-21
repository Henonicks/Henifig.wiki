You might want to convert a henifig file to a json one for reasons I shouldn't, nor
do I care about. Fear not! A simple member function inside `henifig::config_t`
can, and will help you achieve your goal:
```cpp
#include "henifig/json.hpp"
// Required, otherwise the function will be declared but undefined

const std::string json = cfg.to_json();
```
This is it! You now have a string with the json representation of your previous file.
But how does it look?

A to-json conversion has also been made human-readable. In fact,
there's indentation, and if you want to set your own amount of
spaces per indentation offset, simply specify it in the function call:
```cpp
const std::string json = cfg.to_json(8);
```
The default is 4.

Now let's compare two files: a henifig and its child json:
```henifig
# The parent:
/arr[{
  $"1" | true,
  $"2",
  $"3" | [
    1, false
  ]
}, -.1, 'u', false]\
/map{
  $"I will" | ["rise"],
  $"1" | 2
}\
```
And the child:
```json
{
    "arr" : [{
        "1" : true,
        "2" : null,
        "3" : [1, false]
    }, -0.100000, "u", false],
    "map" : {
        "1" : 2,
        "I will" : ["rise"]
    }
}
```
If there's a character that needs escaping, it will be turned from `<original character>`
into `\<escaped character>` if `<character>` is on this list: `" \ b f n r t /`. For example:
```henifig
/hello\ | '	' # the tab character
```
Will turn into:
```json
{
    "hello" : "\t"
}
```
ensuring your data is transformed the way it's supposed to be.
First, include the library:
```cpp
#include "henifig/henifig.hpp"
```
Now you can create a config object and read a file in multiple ways:
```cpp
henifig::config_t cfg_by_filename("path/to/henifig.hfg");
/* Recommended if you can afford newly opening the file as it
   saves the path and if there's an issue parsing the file,
   its path will be given to you in the exception. */

henifig::config_t hfg_post_init;
hfg_post_init.open("path/to/henifig.hfg");
// Same thing as above

// Note: this is C++ so backslashes, quotes and endlines need to be escaped.
const std::string s = " /decl\\ \n "
                      " /hello\\ | \"hi\" ";
henifig::config_t cfg_by_content;
cfg_by_content << s;

std::ifstream hfg("path/to/henifig.hfg");
henifig::config_t cfg_by_ifstream;
cfg_by_ifstream << hfg;
```
In the future, I'll refer to a `henifig::config_t` object by `cfg`.

This library introduces a few other types: `value_t`, an `value_variant` wrapper
where the wrapped is an alias:
```cpp
using value_variant = std::variant
<unset_t, declaration_t, std::string, char, double, unsigned long long, long long, array_t, map_t>;
```
Where `unset_t` is an empty struct used to mark a value unset, `declaration_t` is an empty struct
used to mark a value as one that exists, `array_t` and `map_t` are wrappers around `value_array` and
`value_map` respectfully. the last two `_t` types are used to mark a value as a reference to an
array/map and you can get said container implicitly, using the conversion operator, or
explicitly, using the `.get()` member function. `value_array` and `map_array` are defined as:
```cpp
using value_array = std::vector <value_t>;
using value_map = std::map <std::string, value_t>;
```
If you want to see which values `cfg` has at runtime to make sure
the library didn't malfunction, you can enable debug logging
before parsing:
```cpp
henifig::process_logger::set_enabled(true);
// parse in one of the ways mentioned above
```
Now you're ready to use the values. Here's how to access them:
```cpp
// Implicitly define the type you want to get
const auto& var = cfg["hello"].get < <type> >();
// You can't edit anything in cfg so might as well make var a const ref

// Implicitly define the type you want to get
const std::string& s = cfg["hello"];

s = cfg["hello"];
// Error: ambiguous call. Resolved by calling .get().
```
Also, since `array_t` and `map_t` have an implicit conversion operator each, you can do:
```cpp
const value_array& arr = cfg["arr"];
const   value_map& map = cfg["map"];
```

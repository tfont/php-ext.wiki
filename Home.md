## Data Types (Libraries)

* ArrayList
  * AssociativeArray
  * EnumerativeArray / NumericArray (Numerically Indexed)
* DictionaryObject
* BinaryString
* FileSystem (filesystem abstraction)
  - FileSystem::get_filename_from_path() = basename()
  - FileSystem::get_path_parts() [return objects instead of array elements] = pathinfo()
* Validation
* (Object Serialization)
* (Proxy Generation)

**Example of using scalar values for each data type**
```php
        $test = assign::BinaryString('test');
$char = $test->substring(1, 3)
             ->length();

          $length = assign:SmallInteger($char);
$string = $length->square_root()
                 ->toString();

$data = assign::ArrayList([$a, $b, $c, $d, $e, $f, $g]);

$start_value = $data->first_value()->string_length();          // strlen(reset($data));
$end_value   = $data->last_value()->string_length()->count();  // count(strlen(end($data);
```

* strpos
* strrpos
* stripos
* strripos
* strstr
* strchr
* strrchr
* stristr

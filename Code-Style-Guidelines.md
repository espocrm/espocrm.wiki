### 1. Use 4 Spaces for Indentation

### 2. Follow Naming Conventions
* camelCase for variables and properties.
* camelCase for method and functions.
* UpperCamelCase for classes.
* UPPER_CASE_UNDERSCORE for constants.

### 3. Follow File Naming Conventions
* UpperCamelCase for files and directories which represent PHP classes and namespaces.
* hyphen-lower-case for JavaScript files, frontend directories and templates.
* UpperCamelCase or camelCase for JSON files of metadata.

### 4. Brace Style
Braces go on the next line only for PHP class and method definitions. In all other cases braces go on the same line as the code before them.

```php
class SomeClass
{
    private $name;

    public function getName(): string
    {
        return $this->name;
    }

    public function process(
        string $type,
        Params $params
    ): void {
       
    }
}
```

```javascript
define('views/fields/url', 'views/fields/varchar', function (Dep) {

    return Dep.extend({    
    
        type: 'url',
        
        getUrl: function () {
            let url = this.model.get(this.name);

            if (!url) {
                return null;
            }
    
            if (!(url.indexOf('http://') === 0) && !(url.indexOf('https://') === 0)) {
                url = 'http://' + url;
            }

            return url;
        },                                    
    
    });
});
```

### 5. Use Namespaces for PHP Class Names

### 6. Follow PSR-1 and PSR-12
* [PSR-1](https://www.php-fig.org/psr/psr-1/)
* [PSR-12](https://www.php-fig.org/psr/psr-12/)

### 7. Naming recommendations

* `variableNameList` - for arrays, collections.
* `variableNames` or `variableNameMap` - for associative arrays, maps, js objects.
* Interfaces should not contain `Interface` word. Examples: `Processor`, `Processable`.
* Factories should end with `Factory`. Example: `BeanFactory`. 

### 8. Separate groups of code with empty lines:

Example:

```php
$object = $builder
    ->setName($name);
    ->setType($type)
    ->build(); // empty line after a group

if ($someCondition) { // empty line before if-block
    return null;
} // empty line after if-block

return $object; // empty line before return
```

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
...
class Meeting extends Entity
{
    protected $name;

    protected function getDateStart(?string $test = null) : ?string
    {
        if (!$this->has('dateStart')) {
            return null;
        }
        return $this->valueContainer['dateStart'];
    }
}
```

```javascript
define('views/fields/url', 'views/fields/varchar', function (Dep) {

    return Dep.extend({    
    
        type: 'url',
        
        getUrl: function () {
            var url = this.model.get(this.name);
            if (url && url != '') {            
                if (!(url.indexOf('http://') === 0) && !(url.indexOf('https://') === 0)) {
                    url = 'http://' + url;
                }
                return url;
            }
            return url;
        },                                    
        
        ...
    
    });
});
```

### 5. Use Namespaces for PHP Class Names

### 6. Follow PSR-1 and PSR-2
* [PSR-1](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md)
* [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md)

### 7. Naming recommendations

* variableNameList - for arrays, collections;
* variableNames or variableNameMap - for associative arrays, maps, js objects.

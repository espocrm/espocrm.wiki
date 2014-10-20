### 1. Use 4 Spaces for Indentation

### 2. Follow Variable Naming Conventions
* camelCase for variables and properties.
* camelCase for method and functions.
* UpperCamelCase for classes.
* UPPER_CASE_UNDERSCORE for contacts.

### 2. Follow File Naming Conventions
* UpperCamelCase for files and directories which represent PHP classes and namespaces.
* hyphen-lower-case for JavaScript files and directories which contain JavaScript.
* hyphen-lower-case for template files (*.tpl).
* UpperCamelCase or camelCase for metadata JSON files.

### 4. Brace Style
Braces go on the next line only for PHP class and method definitions. In all other cases braces go on the same line as the code before them.

```php
...
class Meeting extends Entity
{
    protected $name;

    protected function getDateStart($yoMan = null)
    {
        if (!$this->has('dateStart')) {
            return 'wazzup!!!';
        }
        return $this->valueContainer['dateStart'];
    }
}
```

```javascript
Espo.define('Views.Fields.Url', 'Views.Fields.Varchar', function (Dep) {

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

### 5. Use Namespaces for php Class Names

### 6. Follow PSR-1 and PSR-2
* [PSR-1](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md)
* [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md)
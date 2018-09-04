# 1. composer.json
```
{
    "autoload": {
        "psr-4": {
            "Xinmoy\\": "Xinmoy/",
            "Demo\\Service\\": "Demo/Service/",
            "Demo\\Model\\": "Demo/Model/",
            "Demo\\Cache\\": "Demo/Cache/"
        }
    }
}
```
* Define service namespace as `Demo\\Service\\` in `Demo/Service/`.
* Define model namespace as `Demo\\Model\\` in `Demo/Model/`.
* Define cache namespace as `Demo\\Cache\\` in `Demo/Cache/`.
# The `PclExceptionWithCode` class

## Introduction

The PclExceptionWithCode class provides an extendable exception intended to allow defining and using error codes
specific to the exception's scope.

This class extends [\Exception](http://php.net/manual/en/class.exception.php)

## Class synopsis

```php
PclExceptionWithCode extends \Exception {
    /* Constants */
    const ERR_UNDEFINED = -1

    /* Methods */
    public void __construct ( [ string $message = "" [, integer $code = self::ERR_UNDEFINED [, Exception $previous = null ] ] ] )
}
```

## Changelog
| Version | Description |
| ----------- | ----------- |
| [v1.0.0](https://github.com/SierraKomodo/PhpCommonLibrary/releases/tag/v1.0.0) | `PclExceptionWithCode::Class` introduced |

## Table of Contents
* [PclExceptionWithCode::__construct](API-PclExceptionWithCode-__construct) - Construct a new `PclExceptionWithCode` object

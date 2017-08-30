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

    /* Inherited Properties */
    protected int $code ;
    protected string $file ;
    protected int $line ;
    protected string $message ;

    /* Methods */
    public void __construct ( [ string $message = "" [, integer $code = self::ERR_UNDEFINED [, Exception $previous = null ] ] ] )

    /* Inherited Methods */
    final public string Exception::getMessage ( void )
    final public Throwable Exception::getPrevious ( void )
    final public mixed Exception::getCode ( void )
    final public string Exception::getFile ( void )
    final public int Exception::getLine ( void )
    final public array Exception::getTrace ( void )
    final public string Exception::getTraceAsString ( void )
    public string Exception::__toString ( void )
    final private void Exception::__clone ( void )
}
```

## Changelog
| Version | Description |
| ----------- | ----------- |
| [v1.0.0](https://github.com/SierraKomodo/PhpCommonLibrary/releases/tag/v1.0.0) | `PclExceptionWithCode::Class` introduced |

## Table of Contents
* [PclExceptionWithCode::__construct](API-PclExceptionWithCode-__construct) - Construct a new `PclExceptionWithCode` object

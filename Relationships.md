This document aims to list all of the potential relationships between the documentable entities. Note that often the relationships are 'duplicated' because we may often want both directions.

## Files

 * **Which files are included**
 * **Where this file is included** (file/method/function)
 * **Which classes/functions/hooks/constants are defined in this file**

## Functions

 * **Where this function is defined** (file)
 * **Which files/classes/methods/functions are used**
 * **Which files/methods/functions use this one**
 * **Which constants are defined**
 * **Which constants are used**
 * **Which hooks are defined**
 * **Which hooks are used**
 * **Which hooks is this function hooked into**

## Classes

 * **Where this class is defined** (file)
 * **Which methods does it define**

## Methods

 * **Where this method is defined** (class)
 * **Which classes/methods/functions are used**
 * **Which methods/functions use this one**
 * **Which constants are defined**
 * **Which constants are used**
 * **Which hooks are defined**
 * **Which hooks are used**
 * **Which hooks is this method hooked into**

## Hooks

 * **Where this hook is defined** (file/function/method)
 * **Where this hook is used** `add_action()`/`add_filter()` (file/function/method)
 * **Which functions/methods are hooked into this hook**

## Constants

 * **Where this constant is defined** (file/function/method)
 * **Where this constant is used** (file/function/method)

## Others

 * What about properties? These aren't currently stored at all. Should they be treated independently of classes or just part of a class' content? What about where a property is used or is that overkill?
 * Similarly for class constants (unused in core)
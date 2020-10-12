You can change some parts of the `xploder.php` file for your own needs.
You are welcomed to send a [suggestion](https://github.com/Dreller/xploder/issues/new?labels=suggestion) to add new customizations!

## Exploded parts count
When then file explode, you can change how many parts will be left.
Update the value of variable `$parts`.  By default, it's set to `8`.  Change this value if you want more or fewer parts.

Also, you can change this value, on the go, using function `setParts()`.

## Exploded parts prefix
When the file is exploded, all parts will be named this way:  [prefix][counter]
The counter is a number (1, 2, 3, ...), left-padded with zeros to fill 4 characters.  So it will go like: 0000, 0001, 0002, etc.
You can control the prefix by changing the value of variable `$prefix`.  
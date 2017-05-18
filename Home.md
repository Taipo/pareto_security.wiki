# What is Pareto Security?

Pareto Security is a plugin designed principally for Wordpress but will work on other platforms. It's purpose is to capture attacks as they come in and prevent them from executing.

# How to Use

### Server Requirements
PHP >= 5.3

### Wordpress: 
Add Pareto Security via the provided plugin function.
Once installed and activated, mouse over Settings and select Pareto Security Dashboard from the drop down menu.
From the Dashboard you can change settings and also view a log of incoming attacks that were blocked.

### Other:
Upload the 4 files into a directory called /pareto-security/ and then include pareto_security.php into the beginning of your PHP code.
```
require_once( '/home/user/public_html/pareto-security/pareto-security.php' );
```
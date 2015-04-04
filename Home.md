# Welcome to the vanqard/passman wiki

This library was created to simplify the process of using a best practice approach to hashing and checking passwords through the use of PHP's password_* functions. It also exists to provide a convenient object oriented wrapper context around those functions.

Installation via composer is the recommended method, since this will also take care of autoloading for you. The code is compliant with the PSR-4 standard for autoloading though, so even if you don't use composer's autoloader (why not!?), you should have no problem employing or creating your own. 

## Basic usage

The simplest use case is quite straight forward. Once your autoloading is taken care of, the following code snippet will get you an instance of the PasswordManager

    <?php
    use Vanqard/PassMan/PasswordManager;
    
    $pm = PasswordManager::factory();

Without passing any parameters to the factory method, the PasswordManager instance will be configured by default with a bcrypt hasing algorithm whose cost parameter is set to 10. You should however tune the cost value to better suit your server environment, with a goal of between 0.1 and 0.5 seconds as being the time it takes to generate the hash. 

Modifying the algorithm setup in the PasswordManager is just a matter of passing in the appropriate parameters

    $pm = PasswordManager::factory(PASSWORD_BCRYPT, array("cost" => 12));

You may then proceed to use the $pm instance to hash and verify passwords as well as to test whether a password hash needs to be upgraded. 

The method names available on the PasswordManager instance map directly to the underlying function names that they ultimately consume. Here's a handy table to illustrate this

| METHOD NAME | CORRESPONDING FUNCTION |
|------------------|--------------------|
| passwordHash()   | [password_hash()](http://php.net/manual/en/function.password-hash.php)    |
| passwordVerify() | [password_verify()](http://php.net/manual/en/function.password-verify.php)  |
| passwordNeedsRehash() | [password_needs_rehash()](http://php.net/manual/en/function.password-needs-rehash.php) |
| passwordGetInfo() | [password_get_info()](http://php.net/manual/en/function.password-get-info.php) |


### To generate a hash

To generate a hash, just pass the user supplied password to the passwordHash() function like this. 

    $hash = $pm->passwordHash($userPassword);

You should then store the $hash value in your database/record store/ persistance layer so that it may be verified against future logins. 

### To verify a user password

Once you have the hash stored, you can check a user's password against it in this manner

    <?php

    $rawPassword = $_POST['password'];   // from a log in form
    $storedHash = $dbResult['passwordhash'];  // from your application's storage

    if ($pm->passwordVerify($rawPassword, $storedHash)) {
        // passwords match - continue to log the user in
    } else {
        // passwordVerify returned false - show an error to the user
    }

### Testing where a password hash needs to be upgraded. 

From time to time, it may be necessary to re-tune the hashing cost or use a different algorithm altogether. Rather than performing a site wide password reset on your user accounts, the passwordNeedsRehash() method makes it possible to incrementally upgrade your stored hashes to the new requirements *as each user logs in*. 

This is achieved like by adding the passwordNeedsRehash() test inside the passwordVerify() conditional clause. 


    if ($pm->passwordVerify($rawPassword, $storedHash)) {
        // passwords match - test for rehash need
        if ($pm->passwordNeedsRehash($storedHash)) {
            $newHash = $pm->passwordHash($rawPassword);

            // update user record with the $newHash value then proceed with log in
        } 
    } else {
        // passwordVerify returned false - show an error to the user
    }


    
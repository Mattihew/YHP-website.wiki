# [Password Salting and Hashing](https://crackstation.net/hashing-security.htm#properhashing)

## To Store a Password

Generate a long random salt using a CSPRNG.
1. Prepend the salt to the password and hash it with a standard password hashing function like Argon2, bcrypt, scrypt, or PBKDF2.
2. Save both the salt and the hash in the user's database record.

## To Validate a Password

1. Retrieve the user's salt and hash from the database.
2. Prepend the salt to the given password and hash it using the same hash function.
3. Compare the hash of the given password with the hash from the database. If they match, the password is correct.     Otherwise, the password is incorrect.
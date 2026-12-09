# Penetration Testing

## Jacob Unalp

### Self Attacks

#### Attack 1: Login with Empty Password
JWT Pizza's database.js line 64 contains a vulnerability where if password evaluates to falsy, the hash check is bypassed. Associated with Identification and Authentication failures from the OWASP Top 10. Confirmed with Sniper Attack attempting to login a user with an empty password, response status was 200. The fix replaces the line with  `if (!user || !password || !(await bcrypt.compare(password, user.password))) {`.

#### Attack 2: Any Authenticated User can delete a franchise
Previously discovered during unit testing, any authenticated user has the ability to delete a franchise thanks to the lack of any authentication or authorization middleware before calling `DB.deleteFranchise`. Added an authentication check before being able to delete a franchise.

#### Attack 3: Any Authenticated User can list all users
In the code, it appears that any user can list all users and get the email, name, and roles of the user. Attack attempts to get this list of users as a non-admin user failed, but updated code anyway to allow only admins to get a list of users.

#### Attack 4: SQL Injection risk in updateUser
In updateUser, there is a risk of SQL Injection. The code inserts the parameters directly into the SQL string. This creates a large risk of injection. Verified by attempting to insert harmless marker in the name field, stored exactly as text. Updated so that the injection risk is gone. 

#### Attack 5: Stack Trace exposed when an invalid response is received
When a malformed request is received, the code sends the stack trace as a response which can expose implementation details. This falls under Security Misconfiguration. Verified with attack using Burp Repeater, removed stack trace reporting from error reports.

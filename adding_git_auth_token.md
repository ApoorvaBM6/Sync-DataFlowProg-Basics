# Adding authentication token to avoid typing password when pulling/pushing

When you pull from or push to your Gitlab repository you must enter
your ISAE SI login and password. To avoid that, you can create a
[personal access
token](https://en.wikipedia.org/wiki/Personal_access_token) and store
it on your computer.

To do so:

1. go to
   https://gitlab.isae-supaero.fr/-/user_settings/personal_access_tokens
2. click on `Add new token`
3. give the token a name, for instance `TCS1-IN Gitlab access token`
4. you may set an expiration date for the token or remove it (in which
   case the token will always be valid)
5. select `api`
6. click on `Generate personal access token`

   The token will be displayed (it is a string with letters and
   numbers). Copy it.

> :warning: **Beware**
>
> this is your only chance to copy it!

7. open the `~/.git-credentials` file with the following command

   ```bash
   code ~/.git-credentials
   ```
8. enter the following line in the file

    ```text
    https://LOGIN:TOKEN@gitlab.isae-supaero.fr
    ```

    where

    - `LOGIN` is your ISAE login (`c.tasson` for instance)
    - `TOKEN` is the token previously copied

    Do not forget the `:` between the login and the token.
9. save the file
10. go to your `mae501-students-2425` directory:

    ```bash
    cd mae501-students-2425
    ```
11. execute the following command:

    ```bash
    git config credential.helper "store"
    ```

Normally you should be able to push/pull from ISAE Gitlab without
entering your login and password.

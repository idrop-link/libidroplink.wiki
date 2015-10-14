The following code represents a simple authentication flow given a users email and password.

```
int main(int argc, char **argv)
{
    char *base,
         *id,
         *token;

    /* part 1: allocate the error struct that holds further information if
       anything unexpected happens (one of the functions returns NULL). */
    struct error *err = malloc(sizeof(struct error));

    /* part 2: this is the base URL of the drop.link installation at the
       project's website itself. we can't know where the installation is,
       so clearly this is something you have to provide. */
    base = "http://idrop.link/api/v1";

    /* part 3: the API communicates on ids and tokens, not on real
       credentials. so we need to fetch the id for the user with
       the email `foo@bar.de` (completely fictional!) to allow
       subsequent API calls for that user */
    id = get_id_for_email(base, "foo@bar.de", "foobar", err);
    
    /* error handling for the function above is omitted for clarity. in
       reality you *should* check if id is NULL! */

    /* part 4: next up is the token. it is used in combination with the
       email instead of a password to authenticate the user in the future.
       be careful about the token though
       as if the token, email and id are compromised, the "attacker"
       would've have access to the users data!
    token = get_auth_token_for_id(base, id, "foo@bar.de", "foobar", err);

    printf("token for id `%s`:\n%s\n", id, token);

    return 0;
}
```

**Note:** The credentials are fictional, they won't work.
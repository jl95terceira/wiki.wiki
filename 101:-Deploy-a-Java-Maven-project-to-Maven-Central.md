Useful references: 

- https://central.sonatype.org/publish/publish-maven/
- https://central.sonatype.org/publish/requirements/

TLDR of the above, below

___

Requirements, besides Java and Maven (`mvn`):

- A [SonaType](https://central.sonatype.com/) account

  Related to the account, you need:

  - An approved [namespace](https://central.sonatype.com/publishing/namespaces)

    If you signed in with Github, a namespace is added for you automatically. You must then use this namespace as your Maven project's *group ID* (`<groupId>...</groupId>` in the POM).

- [GnuPG](https://www.gnupg.org/download/index.html) (`gpg`)

Steps:

1. Check if you already have keys.

   ```
   gpg --list-keys
   ```

1. If not, generate.

   ```
   gpg --gen-key
   ```

1. 

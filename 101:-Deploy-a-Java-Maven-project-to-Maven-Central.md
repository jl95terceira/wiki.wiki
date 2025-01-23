Useful references: 

- https://central.sonatype.org/publish/publish-maven/
- https://central.sonatype.org/publish/requirements/

TLDR of the above, below

___

One-time setup, assuming you have a JDK and Maven (`mvn`) installed already:

1. create a [SonaType](https://central.sonatype.com/) account

   Related to the account, you need:

   - an approved [namespace](https://central.sonatype.com/publishing/namespaces)

     If you signed in with Github, a namespace is added for you automatically. You must then use this namespace as your Maven project's *group ID* (`<groupId>...</groupId>` in the POM).

   - a [user token](https://central.sonatype.com/account)

     The token is a combination of username and password. 

1. install [GnuPG](https://www.gnupg.org/download/index.html) (`gpg`)

   Generate keys like so. You will be asked to specify a passphrase for them.

   ```
   gpg --gen-key
   ```
   To check existing keys, check like so.

   ```
   gpg --list-keys
   ```

   You will get output as follows.

   ```
   pub   ed25519 2025-01-07 [SC] [expires: 2028-01-07]
         {YOUR GPG KEYNAME}
   uid           [ultimate] João Luís Ornelas da Silva <jl95terceira@gmail.com>
   sub   cv25519 2025-01-07 [E] [expires: 2028-01-07]
   ```

1. specify the following build plugins in the Maven project's POM (under `<build><plugins>`)

   ```
   <plugin>
       <groupId>org.sonatype.central</groupId>
       <artifactId>central-publishing-maven-plugin</artifactId>
       <version>0.6.0</version>
       <extensions>true</extensions>
       <configuration>
           <publishingServerId>central</publishingServerId>
       </configuration>
   </plugin>
   <plugin>
       <groupId>org.apache.maven.plugins</groupId>
       <artifactId>maven-gpg-plugin</artifactId>
       <version>3.2.7</version>
       <executions>
           <execution>
               <id>sign-artifacts</id>
               <phase>verify</phase>
               <goals>
                   <goal>sign</goal>
               </goals>
               <configuration>
                   <keyname>${gpg.keyname}</keyname>
                   <passphrase>${gpg.passphrase}</passphrase>
               </configuration>
           </execution>
       </executions>
   </plugin>
   ```

1. write the Maven Central user token and the GPG name and passphrase to your Maven `settings.xml` (by default in directory `.m2` in the user's home path) 

   The settings file should look like so.

   ```
   <settings>
     <servers>
       <server>
         <id>central</id>
         <username>{YOUR TOKEN USERNAME}</username>
         <password>{YOUR TOKEN PASSWORD}</password>
       </server>
       ...
     </servers>
     ...
     <profiles>
       <profile>
         <id>{YOUR ID - whatever you want e.g. "jl95"}</id>
         <activation>
           <activeByDefault>true</activeByDefault>
         </activation>
           <properties>
             <gpg.keyname>{YOUR GPG KEYNAME}</gpg.keyname>
             <gpg.passphrase>{YOUR GPG PASSPHRASE}</gpg.passphrase>
           </properties>
       </profile>
       ...
     </profiles>
     ...
   </settings>
   ```
___ 

If you have set-up already, simply run

```
mvn source:jar javadoc:jar deploy
```

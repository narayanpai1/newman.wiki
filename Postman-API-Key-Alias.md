# Postman-API-Key Alias

The Postman-API-Key Alias allows the user to save frequently used API Keys with an alias. When used with the help of an environment variable, it acts as a session to ensure continual access to Postman-Cloud resources via its ID/UID.

## Table of contents

1. [Creating an alias](#creating-an-alias)
2. [Deleting an alias](#deleting-an-alias)
3. [Usage](#usage)
    1. [Command-option](#command-option)
    2. [Environment-variable](#environment-variable)

## Creating an alias
An alias is created with the help of the `login` command.

<img src="https://user-images.githubusercontent.com/43881774/90559169-dad85a00-e1ba-11ea-8b87-d1bfc9c77502.gif" width="500">

Internally, this information would be stored in the config file located in the Postman Config folder, ie `~/.postman/newmanrc` (in *nix-based systems) or `C:\Users\$user\.postman\newmanrc` (in Windows systems).

If there is a need for project-specific aliases, this information can be copied to the `.newmanrc` file in the project folder as well.

## Deleting an alias
The `logout` function is used to delete an alias present in the default config file.

<img src="https://user-images.githubusercontent.com/43881774/90560535-e2006780-e1bc-11ea-90e0-f2db4726d03b.gif" width="500">

## Usage
In the run command, if the collection or the environment provided is a Postman ID/UID/URL, Newman looks up for the Postman API Key (either directly or through its alias) to access it. If both the `postman-api-key` and the `postman-api-key-alias` option are not provided, Newman uses the `default` alias.

### Command Option
The stored api-key-alias can be referenced using the `postman-api-key-alias` option as follows.
``` console
$ newman run $postman_collection_id --postman-api-key-alias=$alias
```

### Environment variable
The alias to be used can be referenced through `POSTMAN_API_KEY_ALIAS` environment variable as well.

This medium turns out to be very useful in case one needs continuous access to remote resources. A user can think of it as a session that keeps him/her logged-in until the shell is closed.

The following steps should be performed to create and use this virtual session.
1. Set the alias to be used for the session.
    1. In *nix-based systems
        ``` console
        $ export POSTMAN_API_KEY_ALIAS=$alias
        ```
    2. In Windows systems
        ``` console
        $ set POSTMAN_API_KEY_ALIAS=$alias
        ```
2. Reference the Postman resources in the run command using their ID/UID/URL.

**Note**: One can check the current value of `POSTMAN_API_KEY_ALIAS` as shown below.
1. In *nix-based systems
    ``` console
    $ echo $POSTMAN_API_KEY_ALIAS
    ```
2. In Windows systems
    ``` console
    $ echo %POSTMAN_API_KEY_ALIAS%
    ```

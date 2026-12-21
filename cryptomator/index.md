Cryptomator
====

:::{toctree}
:hidden:
:titlesonly:
architecture/index
../tutorials/vault_localdisk
:::

:::{image} https://cryptomator.org/img/logo.svg
:alt: Cryptomator
:width: 128px
:align: right
:::

Cyberduck, Mountain Duck and Cyberduck CLI include support for client-side encryption with [Cryptomator](https://cryptomator.org/) interoperable vaults. Files are encrypted on your computer before they are uploaded, so your data is protected at rest on any server or cloud storage regardless of the provider's infrastructure.

:::{image} _images/Browse_Cryptomator_Vault.gif
:alt: Browse Cryptomator Vault
:width: 600px
:::

Compared to other client-side encryption solutions, the Cryptomator based approach has a few crucial advantages:

- In addition to file contents, file and directory names are encrypted and directory structures obfuscated.
- No online services, no subscriptions, no accounts.
- No need to share your cloud storage provider credentials.
- Vaults are interoperable with the [Cryptomator](https://cryptomator.org/) apps for desktop and mobile.

Cryptomator and Cyberduck are free and open-source software. Anyone can audit the source code, so there is no security by obscurity, no hidden backdoors from third parties and no need to trust anyone except yourself. Refer to the [Encryption Security Architecture](architecture/index.md) for technical details.

:::{tip}
You do not need to have the Cryptomator desktop app installed to access vaults using Cyberduck or Mountain Duck.
:::

## Getting Started

1. **[Create a vault](#create-new-vault)** in a folder on your server or cloud storage and choose a passphrase.
2. **[Unlock the vault](#unlock-vault)** by opening its folder and entering the passphrase. Optionally [save the passphrase](#save-passphrase) in the keychain.
3. **Add files** by uploading or [moving them into the unlocked vault](#moving-files-into-vault). Files are encrypted before they leave your computer.

## Availability

| Application | Usage |
|---|---|
| **[Cyberduck](../cyberduck/index.md)** | Browse multiple vaults in the [browser](#browser) window and transfer files from and to vaults. |
| **[Mountain Duck](../mountainduck/index.md)** | Lock and unlock vaults from the context menu in Finder and File Explorer and work with decrypted files on the mounted volume. |
| **[Cyberduck CLI](../cli/index.md#cryptomator)** | List, download and upload files in vaults from the command line using the `--vault` option. |

Vaults stored on your computer, for example in a folder synchronized by a desktop client, can be opened as well. Refer to [Access Vaults on Local Disk](#access-vaults-on-local-disk).

## Vault Format

Cyberduck and Mountain Duck support Cryptomator vault [format versions 7 and 8](https://docs.cryptomator.org/misc/vault-format-history/). New vaults are created using version 8 by default. If you have a version 6 vault, it must be [migrated](#migration-from-version-6) before use.

## Create new Vault

You can create a new vault directory anywhere on your remote storage. This will initialize the vault with a `masterkey.cryptomator`. A backup of the master key file (`masterkey.cryptomator`) is saved in user defaults. The encrypted keys in `masterkey.cryptomator` are not more sensitive than the encrypted files in the vault. For technical aspects, refer to [Masterkey Derivation](https://docs.cryptomator.org/en/latest/security/architecture/#masterkey-derivation).

:::::{tabs}
::::{group-tab} Cyberduck

Choose *File → New Vault…* to create a new vault. 

:::{image} _images/New_Encrypted_Vault_File_Menu_Option.png
:alt: New Encrypted Vault File Menu Option
:width: 600px
:::

::::
::::{group-tab} Mountain Duck

1. Choose *New Vault…* from the Finder Extension toolbar or context menu using right-click in Finder or Windows Explorer.

    :::{image} _images/Mountain_Duck_Create_New_Vault_Windows_Explorer.png
    :alt: Mountain Duck Create New Vault (Windows Explorer)
    :width: 400px
    :::

1. Choose a name for the Vault folder and a passphrase to secure the Vault.

    :::{image} _images/Create_New_Vault.png
    :alt: Create New Vault
    :width: 400px
    :::

::::
:::::

## Unlock Vault

### Discovery

When _Preferences → Cryptomator → Auto detect and open vault in browser_ is enabled, opening a directory in the browser that is a Cryptomator Vault, a prompt is displayed to unlock the vault using the provided passphrase and decrypt the directory and filenames. If you cancel the prompt, the encrypted vault content is displayed.

:::{note}
A vault is only detected if `masterkey.cryptomator` or `vault.cryptomator` are found as one of the 10 files of the directory listing retrieved from the server.
:::

:::::{tabs}
::::{group-tab} macOS

:::{image} _images/Mountain_Duck_Unlock_Vault.png
:alt: Mountain Duck Unlock Vault
:width: 400px
:::

::::
::::{group-tab} Windows

:::{image} _images/Mountain_Duck_Unlock_Vault_Windows.png
:alt: Mountain Duck Unlock Vault (Windows)
:width: 400px
:::

::::
:::::

### Manual

::::{tabs}
:::{group-tab} Cyberduck

Choose the *Cryptomator* button in the toolbar or *File → Unlock Vault* and *File →Lock Vault* menu to unlock or lock a vault respectively.

:::
:::{group-tab} Mountain Duck

Lock and unlock vaults within the Finder or Windows Explorer using the context menu:

 * *Mountain Duck → Cryptomator → Lock Vault*
 * *Mountain Duck → Cryptomator → Unlock Vault*

:::
::::

:::{attention}
The menu option is disabled if you have set Preferences → Cryptomator → Auto detect and open vault in browser
:::

### Save Passphrase

Check *Save Password* to save the master key file passphrase of vaults.

:::::{tabs}
::::{group-tab} macOS

Manage your passwords with *Keychain Access.app* on Mac. Refer to the [Keychain Access User Guide](https://support.apple.com/kb/PH20093?locale=en_US). Another application that wants to access the vault passphrase from the login keychain will trigger a permission prompt.

:::{image} _images/Keychain_Access_Cryptomator_Passphrase.png
:alt: Keychain Access Cryptomator Passphrase
:width: 400px
:::

::::
::::{group-tab} Windows

Passwords are saved in the *Credential Manager*. You can view and delete your saved login information in *Control Panel → User Accounts → Credential Manager → Windows Credentials*.

::::
:::::

### File Transfers

File transfers require you to unlock the vault again unless you have chosen to save your vault passphrase in the keychain.

### Renaming

When renaming a vault the behaviour depends on whether the vault is locked or unlocked:
- Renaming a _locked_ vault will rename the vault folder with no changes to the encrypted contents.
- Renaming an _unlocked_ vault changes it to regular folder with decrypted contents.

## Browser

You can open and browse multiple vaults on a server in a single browser window. For each vault to be opened you will be prompted to enter your passphrase to decrypt the filenames. Decrypted filenames when browsing a vault will show a padlock overlay icon.

:::{image} _images/Cryptomator_Vault_Browser.png
:alt: Cryptomator Vault Browser
:width: 600px
:::

### Moving Files Into Vault

You can move files from and to the vault. Because files need to be encrypted or decrypted respectively they pass through your local computer and cannot be moved on the server-side.

:::{attention}
The vault must be unlocked before you move files to it, otherwise the files won't be encrypted.
:::

### Access Vaults on Local Disk

Both [Cyberduck](../cyberduck/index.md) and [Mountain Duck](../mountainduck/index.md) support browsing your local disk to access vaults created on your computer. Refer to the [tutorial](../tutorials/vault_localdisk.md).

## Migration from Version 6

Vault format version 6 is no longer supported. You need to migrate it using the [Cryptomator](https://cryptomator.org/) desktop app to access with Cyberduck or Mountain Duck. Migration requires two steps:

1. Migrate from version 6 to version 7 using Cryptomator Desktop [1.5.19 (macOS)](https://github.com/cryptomator/cryptomator/releases/download/1.5.19/Cryptomator-1.5.19.dmg) or [1.5.17 (Windows)](https://github.com/cryptomator/cryptomator/releases/download/1.5.17/Cryptomator-1.5.17-x64.exe).
2. Optionally migrate from version 7 to version 8 using the latest Cryptomator Desktop.

:::{attention}
Create a backup of your version 6 vault before starting the migration.
:::

:::::{tabs}
::::{group-tab} Cyberduck

1. Uncheck _Cyberduck → Preferences → Cryptomator → Auto detect and open vault in browser_. 
2. Download the vault folder to your local disk.
3. Choose _Add Vault_ in the Cryptomator Desktop application.
4. Choose _Open Existing Vault_ and select the *masterkey.cryptomator* file in the root of the vault folder.
5. Choose _Upgrade Vault_ to migrate the vault to the later newer format.
6. Upload the migrated vault back to your remote storage using Cyberduck.

::::
::::{group-tab} Mountain Duck

1. Uncheck _Preferences → Cryptomator → Auto detect and open vault in browser_.
2. Locate the *masterkey.cryptomator* in the root of the vault folder.
3. Choose _Add Vault_ in the Cryptomator Desktop application.
4. Choose _Open Existing Vault_ and select the *masterkey.cryptomator* file in the root of the vault folder.
5. Choose _Upgrade Vault_ to migrate the vault to the later newer format.

::::
:::::

## Known Limitations

- As [name shortening](https://docs.cryptomator.org/en/latest/security/architecture/#name-shortening) is not supported, the maximum length for a filename (including extension) is 146 characters. Note that using non-ASCII characters in your filenames may lower this limit.
- Changing the vault passphrase is currently not supported.
- To delete a vault it cannot be unlocked. Choose *Cancel* in the vault password prompt to skip unlocking the vault after selecting the vault folder for delete.
- Creating or accessing a vault within a vault is currently not supported using Cyberduck.
- Locking or unlocking a vault requires network connectivity using Mountain Duck regardless of the [connect mode](../mountainduck/connect/index.md).

## Preferences

### Auto Detect

Uncheck *Preferences → Cryptomator → Auto detect and open Vault in browser* to disable opening vaults by default when opening the vault directory in the browser.

### Use Keychain

Save the password in Keychain or Credential Manager to unlock vaults automatically upon connecting.

:::{note}
Without saving the vaults passwords using keychain, you will receive passwords prompts for the vaults after reconnecting to the server or cloud storage.
:::

## References

See [Encryption Security Architecture](architecture/index.md).
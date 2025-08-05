## Advantages of Exposing from Container

“Exposing from container” is a feature that lets you use VS Code without needing to install another extension or go through extra configuration to access containers. Setting it up takes less than 5 seconds and gives you, your extensions and the Editor access to commands like PHP, Node.js, npm, WP-CLI, and more, just as if you were working inside the container.

While the Dev Containers extension is great for accessing a container directly, some features behave differently. For example, native file pickers are replaced by the command palette, and extensions must be installed and configured inside the container. The VS Code Manager extension relies on the file picker API for actions like adding new projects or importing databases, and these features behave differently inside a container.

Unlike DDEV commands such as `ddev php`, all exposed commands respect your host working directory, so you can `cd` into any directory and run them with consistent behavior, just as if they were installed on the host.

## How to Expose from Container

**Step 1:**  In the DDEV Manager sidebar, click the option “Configure Expose from Container.”
Alternatively, open the Command Palette and type "ddev expose". Select “DDEV Expose: Configure Expose from Container” and press Enter.

<img width="600" alt="DDEV Expose" src="https://github.com/user-attachments/assets/d25cb27a-dc67-47a0-b925-e24efa993f01" />


**Step 2:** You’ll be prompted to choose how you’d like to configure the exposure: Global or Workspace.

- **Global**: is ideal if you use the same tools across all projects, for example: PHP, Composer, Drush, WP-CLI, etc. This only needs to be done once, and every DDEV project you open in VS Code will have access to the exposed commands.
- **Workspace**: is a better option if the tools you want to expose are specific to the current project and not needed elsewhere.

**You can expose tools globally and per workspace at the same time. If both are configured, you’ll have access to global commands and your current workspace exposed**

**Step 3:** In the final step, you’ll see a list of common tools. The extension will scan your vendor folder and show everything that’s currently installed. You can also add custom tools. [See How to Extend Expose from Container](https://github.com/ddev/vscode-ddev-manager/wiki/Expose-from-container/_edit#how-to-extend-expose-from-container).

Once you’ve selected the tools you want to expose, click OK. Open a new terminal and try a command like `php -v`.

**Note:** If you had any terminals open, VS Code may display a warning letting you know that something changed. Simply close the active terminals and open a new one to apply the changes.

## Remove Exposed Commands from Container

To remove previously exposed commands, follow the same steps as above. In Step 3, simply uncheck the tools you want to remove and click OK. The commands will be removed from the Editor environment.

## How to Extend Expose from Container

You can expose additional tools by modifying your settings.json. Add the following:

```json
"ddevManager.registerPathsToExpose": [
    "/usr/bin/sqlite3"
],
```

These new tools will now appear in the list when configuring exposure. After exposed, you can simply call `sqlite3` (just the name without full path) in the terminal, tasks and extensions.

## Configuring Extensions

Once exposed commands are configured, you don’t need to do anything special, just follow the extension’s setup instructions. Here are a few examples to help you configure some of the most commonly used ones. The following configuration is unrelated to the expose command functionality and simply reflects how each extension works differently.

***

### PHP by DEVSENSE

Install PHPUnit extension from the marketplace: [https://marketplace.visualstudio.com/items?itemName=emallin.phpunit](https://marketplace.visualstudio.com/items?itemName=emallin.phpunit)

Next, expose PHP and Composer and that's it, the extension will detect them and you'll be able to use specific features that depend on those binaries.

***

### PHPUnit

Install PHPUnit extension from the marketplace: [https://marketplace.visualstudio.com/items?itemName=emallin.phpunit](https://marketplace.visualstudio.com/items?itemName=emallin.phpunit)

Next, install PHPUnit in your project:

`composer require --dev phpunit/phpunit`

You have two configuration options:

If you already have PHP exposed, use the following setting in your settings.json:

```json
"phpunit.phpunit": "vendor/bin/phpunit",
```

Alternatively, if you expose `phpunit` directly from the container, you can simply call phpunit from the terminal, tasks, etc. and use this config instead:

```json
"phpunit.phpunit": "phpunit",
```

That’s it. Open any test file and click Run Test. The results will appear in the terminal panel.

***

### PHP Mess Detector

Install PHPMD extension from the marketplace: [https://marketplace.visualstudio.com/items?itemName=ecodes.vscode-phpmd](https://marketplace.visualstudio.com/items?itemName=ecodes.vscode-phpmd)

Then, install PHPMD in your project:

`composer require --dev phpmd/phpmd`

You also have two configuration options:

If PHP is already exposed, add the following to your settings.json:

```json
"phpmd.command": "vendor/bin/phpmd",
```

Or, if you expose phpmd directly from the container:

```json
"phpmd.command": "phpmd",
```

That’s it, PHP Mess Detector is ready to use. Check the extension documentation for details on configuring rules and other advanced options.

***

### PHPStan

Install PHPStan extension from the marketplace: [https://marketplace.visualstudio.com/items?itemName=SanderRonde.phpstan-vscode](https://marketplace.visualstudio.com/items?itemName=SanderRonde.phpstan-vscode)

Then, install PHPStan in your project:

`composer require --dev phpstan/phpstan`

Add your PHPStan configuration file (phpstan.neon.dist) to the root of your workspace.
If you’re using a custom file name, you can set it in the extension settings using `phpstan.configFile`.

You also have two configuration options:

If PHP is already exposed, add the following to your settings.json:

```json
"phpstan.binPath": "php",
"phpstan.binCommand": [
  "vendor/bin/phpstan"
],
```

Or, if you expose phpstan directly from the container:

```json
"phpstan.binCommand": [
  "phpstan"
],
```

***

### PHP Sniffer & Beautifier / phpcs & phpcbf

Install PHP Sniffer & Beautifier extension from the marketplace: [https://marketplace.visualstudio.com/items?itemName=ValeryanM.vscode-phpsab](https://marketplace.visualstudio.com/items?itemName=ValeryanM.vscode-phpsab)

Then, install phpcs in your project:

`composer require --dev squizlabs/php_codesniffer`

You DO NOT need to configure `phpsab.executablePathCS` or `phpsab.executablePathCBF` The extension will automatically detect and use them.

If for some reason you want to add it in the settings you need to configure it like this:

```json
"phpsab.executablePathCS": "./vendor/bin/phpcs",
"phpsab.executablePathCBF": "./vendor/bin/phpcbf",
```

***

### PHP CodeSniffer 

_The extension above is a better option. This one is included only to illustrate how different extensions handle executables._

Install PHP CodeSniffer extension from the marketplace: [https://marketplace.visualstudio.com/items?itemName=shevaua.phpcs](https://marketplace.visualstudio.com/items?itemName=shevaua.phpcs)

Then, install phpcs in your project:

`composer require --dev squizlabs/php_codesniffer`

To make it work, you need to expose phpcs at the workspace level. This is because this extension (and all its forks) ignore your configured executable path and instead prepend the workspace’s full path. Additionally, this extension checks that the binary exists in the specified path, so it must be configured as follows:

```json
"phpcs.executablePath": ".ddev/commands/web/exposed/phpcs",
```

***

### PHP CS Fixer

Install PHP CS Fixer extension from the marketplace: [https://marketplace.visualstudio.com/items?itemName=junstyle.php-cs-fixer](https://marketplace.visualstudio.com/items?itemName=junstyle.php-cs-fixer)

Then, install PHP CS Fixer in your project:

`composer require --dev friendsofphp/php-cs-fixer`

Add your PHP CS Fixer configuration file (.php-cs-fixer.php) to the root of your workspace.

To make it work, you’ll need to expose php-cs-fixer from the container and configure the extension as follows:

```json
"php-cs-fixer.executablePath": "php-cs-fixer",
```

Unlike other extensions, PHP CS Fixer requires the tool itself to be exposed. There’s no universal standard for how extensions execute commands, some will prepend `php` to vendor/bin/phpunit, and will work correctly if PHP is exposed. Others, like this one, may try to run the binary directly (e.g. `vendor/bin/php-cs-fixer`) and will fail. In this case, simply exposing php-cs-fixer from the container ensures the extension can run it correctly.

***

## Troubleshooting

If an extension isn’t working as expected after exposing the commands and configuring it, you can try the following steps:

1.- Enable debugging in the DDEV Manager extension settings by checking “Enable Debug”. Once enabled, every time an extension calls an exposed command, two files will be created in your workspace root: commands-ddev.txt and commands-env-vars.txt. These files contain useful information to help you understand what the extension is doing and how the exposed command is handling it. Remember to disable debugging when you’re done.

2.- Restart your editor
Some extensions (though uncommon) only check for the binary when they are activated. If you configure the exposed commands afterward, the extension may not recheck its existence. A simple restart, or restarting the extensions host will usually fix this.

## Considerations

#### Extension support:

For this method to work, the extension only needs to provide an option to configure the executable path, and all the extensions I tested included this option.

The challenging part, which is unrelated to the expose feature, is that each extension handles the executable path differently. In many extensions, if you configure the path as `phpcs`, the extension simply executes `phpcs`. In others, if you configure it the same way, the extension prepends the workspace path and tries to run it as `/User/name/workspace/phpcs`. Some extensions even check whether `/User/name/workspace/phpcs` actually exists instead of running the `phpcs` command and inspecting the result. Even in these cases, you can still point the extension to the workspace exposed command to make it work. The key point is that every extension behaves differently, so figuring out the correct configuration is essential. If you need help configuring an extension, please open an issue and we’ll be happy to take a look.

#### Project running

Obviously, your project must be running. If it isn’t, extensions like linters will show error notifications every time you open a file. While it’s uncommon, some extensions may only check for the executable when they start or when their configuration changes. In those cases, if you start your project later and an extension still reports errors about the executable, you can open the command palette and type `Restart Extension Host`.

#### VS Code Bug
About `PATH` in macOS. There’s currently a bug in VS Code where, in certain cases, the order of entries in `PATH` is not respected on macOS ([microsoft/vscode#187955](https://github.com/microsoft/vscode/issues/187955)). This means that if, for example, you have PHP installed on your host and also expose PHP from the container, VS Code may use the version from your host machine instead.

It’s not a deal breaker, as the main goal of this feature is to eliminate the need to install development tools on your host system altogether.
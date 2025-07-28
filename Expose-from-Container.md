## Advantages of Exposing from Container

“Exposing from container” is a feature that lets you use VS Code without needing to install another extension or go through extra configuration to access containers. Setting it up takes less than 5 seconds and gives you, your extensions and the Editor access to commands like PHP, Node.js, npm, WP-CLI, and more, just as if you were working inside the container.

While the Dev Containers extension is great for accessing a container directly, some features behave differently. For example, native file pickers are replaced by the command palette, and extensions must be installed and configured inside the container. The VS Code Manager extension relies on the file picker API for actions like adding new projects or importing databases, and these features behave differently inside a container.

## How to Expose from Container

**Step 1:**  In the DDEV Manager sidebar, click the option “Configure Expose from Container.”
Alternatively, open the Command Palette and type "ddev expose". Select “DDEV Expose: Configure Expose from Container” and press Enter.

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
"ddevManager.registerPathsToExpose": {
    "rsync": "/usr/bin/rsync",
    "apt-get": "/usr/bin/apt-get",
    "sqlite3": "/usr/bin/sqlite3"
  },
```

The key is the name of the tool, and the value is its absolute path in the container. These new tools will now appear in the list when configuring exposure.

## Configuring Extensions

You don’t need to do anything beyond following the extension’s setup instructions. Exposing commands makes the extension believe the tools are installed on the host system. That said, here are a few examples to help you configure some of the most commonly used extensions:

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

### PHP Mess Detector

Install PHPMD extension from the marketplace: [https://marketplace.visualstudio.com/items?itemName=ecodes.vscode-phpmd](https://marketplace.visualstudio.com/items?itemName=ecodes.vscode-phpmd)

Then, install PHPStan in your project:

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

## Limitations

There’s currently a bug in VS Code where, in certain cases, the order of entries in `PATH` is not respected on macOS ([microsoft/vscode#187955](https://github.com/microsoft/vscode/issues/187955)). This means that if, for example, you have PHP installed on your host and also expose PHP from the container, VS Code may use the version from your host machine instead.

It’s not a deal breaker, as the main goal of this feature is to eliminate the need to install development tools on your host system altogether.
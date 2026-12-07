# aitechkart.com
A custom website and mobile development company.

## Steps to run this application

### Prerequisite

**PHP Version:** 8.4.22


- Make sure the `.htaccess` file is present in the root folder. If the `.htaccess` file is not present in the root folder, then make it using the below contents with the name `.htaccess` . In this `.htaccess` file, we are routing all the traffic to the `index.php` file, and from the `index.php` file we are sending the request to the correct handler. So, `index.php` file is working as the `Front Controller` of this application.

```
RewriteEngine On
RewriteBase /

# Do not route requests if the file or directory actually exists
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d

# Route everything else to index.php
RewriteRule ^ index.php [L,QSA]
```

- You must be present in the `root` folder of this application and then open the command prompt and run the below command.

```
php -S localhost:8000
```
## Application logs
Logs are written in the `logs` folder which is present in the parallel of the main application folder.

## Packages installed in php folder
To install any package go to `php` folder and install the package there and use accordingly.

- composer require phpmailer/phpmailer
- composer require monolog/monolog

## Secrets
Create a `.env` file and put in the root folder of this application. For your convenience a `.env-sample` is placed in the `root` folder. In the production server replace sample value with the actual one. In case you add a new property in `.env` file, then make sure to add a placeholder in `.env-sample` file.

## PDO MySql Error
The error **Uncaught PDOException: could not find driver** means, PHP is trying to connect to a database using **PHP Data Objects (PDO)**, but the specific database extension is either not installed or not enabled in your PHP configuration.

To enable `PDO MySql` extension in your `php`, follow below steps.

- Open your `php.ini` configuration file 
- search for your database driver `;extension=pdo_mysql`
- Remove the semicolon `(;)` from the start of the line to uncomment and enable it. The uncommented line should like below.

```
iniextension=pdo_mysql
```

## Front End Technologies - Tailwind CSS & PostCSS Setup Guide
### Overview
This README provides a complete guide for installing, configuring, and running Tailwind CSS with PostCSS in your project.
### Prerequisites & Installation
#### Step 1: Install Dependencies
Open your terminal in your project's root folder and run the following command to pull down the packages:

```
npm install tailwindcss @tailwindcss/postcss postcss
```

#### Step 2: Configure PostCSS
Create a configuration file named `postcss.config.mjs` (or `postcss.config.js`) in the root directory of your project. Add the Tailwind PostCSS plugin to it:

```
export default {
  plugins: {
    '@tailwindcss/postcss': {},
  }
}
```

#### Step 3: Import Tailwind into CSS
Open your main source CSS file (usually named `src/input.css`, `main.css`, or `global.css`) and add a regular CSS `@import` line right at the top:

```
@import "tailwindcss";
```

#### Step 4: Run Build Process / Development Server
Start up your project's development server or build watcher to compile your styles:

```
npm run dev
```
Manual Build Setup with PostCSS CLI
If you are running Tailwind CSS manually using PostCSS without a build tool like Vite or Webpack, follow this exact setup to automate your manual build:

1. Install PostCSS CLI
Run this command in your terminal to install the command-line interface for PostCSS as a development dependency:

```
npm install -D postcss-cli
```

2. Folder Structure
Ensure your project files are organized so the script knows where to look. A standard layout includes:

**src/input.css:** Where you write your custom styles and add @import "tailwindcss";.

**dist/output.css:** The final, compiled CSS file that your HTML links to.

3. Configure `package.json` Scripts
Open your `package.json` file. Replace or add the following lines inside your `scripts` block:

```
"scripts": {
    "build:css": "postcss src/input.css -o dist/output.css",
    "watch:css": "postcss src/input.css -o dist/output.css --watch"
}
```

### 4. Run the Compiler
You now have two commands available depending on what you are doing:
* **For Development:** Run `npm run watch:css`. This keeps the terminal active, watches your files for changes, and recompiles instantly.
* **For Production:** Run `npm run build:css`. This compiles your final CSS file a single time.

### For gradient color grid

```
class="p-6 bg-linear-to-br from-amber-400 via-yellow-300 rounded-xl text-black shadow-lg border border-slate-200 hover:shadow-md transition"
```
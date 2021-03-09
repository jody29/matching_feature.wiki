## Text Editors Themes
There are various ways to change the appearance of your code editor to just the way you like it.

For example, you can use color themes. Visual Studio Code already has some themes installed for you. If you are not satisfied with these themes, you can install various color themes in the Extension Marketplace. At the Extension Marketplace you can also install a specific code font. 

Picking the right color theme can be useful when a developer is mostly working at night and likes to have a dark theme.

I decided to use the color theme night owl for my VS code editor. This is because i work a lot at night, so a dark color them fits really well for me. Below you can see how my code editor looks with the night owl color theme. I decided to not install a font since the current font that i am using is totally fine by me.

![Schermafbeelding 2021-03-07 om 15 19 51](https://user-images.githubusercontent.com/66092262/110242992-c3936b00-7f58-11eb-8daf-a475ee40fa26.png)

***

## Text Editor Settings
For the optimal code experience, it's possible to change specific settings in the settings.json file. You can acces this file by using the **Open Settings (JSON)** command or by changing your default settings editor with the ``workbench.settings.editor`` setting.

The location of the user settings file depends on the platform you are using.
* Windows ``%APPDATA%\Code\User\settings.json``
* macOS ``$HOME/Library/Application Support/Code/User/setting.json``
* Linux ``$HOME/.config/Code/User/setting.json``

It's also possible to adjust the settings of specific languages within the ``settings.json`` file. 
```json
{
  "[javascript]": {
    "editor.formatOnSave": true,
    "editor.formatOnPaste": true
  }
}
```

If you want to change the background or foreground color to a specific color, then this is also possible in the ``settings.json`` file.
```json
  "workbench.colorCustomization": {
    "editor.background": "#000088",
    "editor.foreground": "#880000"
  }
```

I have decided to only use the format on safe setting. I think this works much better for me.
![Schermafbeelding 2021-03-07 om 23 32 53](https://user-images.githubusercontent.com/66092262/110257283-78e81200-7f9d-11eb-9179-ec182ff83698.png)


***


## Text Editors Extensions
To make the coding experience even better, it is also possible to install various extensions via the **Extensions Marketplace**.

I have decided to install the terminal extension for VS Code. This way i will have my terminal within my code editor, which means i won't have to switch between editor and terminal anymore.

![Schermafbeelding 2021-03-07 om 23 52 15](https://user-images.githubusercontent.com/66092262/110257915-4ab80180-7fa0-11eb-957c-f328e28d57ab.png)

***

## Linters and Formatters
For linting I have decided to install ESLint. This tool is for identifying and reporting on patterns found in ECMAScript/JavaScript code, with the goal of making code more consistent and avoiding bugs. ESLint is similar to JSLint and JSHint, but there are a few pro's to ESLint:

* ESLint uses Espree for JavaScript parsing.
* ESLint uses an AST to evaluate patterns in code.
* ESLint is completely pluggable, every single rule is a plugin and you can add more at runtime.

Below you can see my ``.eslintrc.json`` file. In the rules, i decided to not give a error when there are no semicolons used. For the quotes i decided to only use single quotes. <br>

<img width="326" alt="Schermafbeelding 2021-03-09 om 19 52 30" src="https://user-images.githubusercontent.com/66092262/110522366-1adc3b80-8111-11eb-9f57-9bb4fd17c2dc.png">

I have also installed a formatter. I have chosen to install prettier. I think that prettier is much easier to understand and works much better for me than a formatter like Editorconfig.

This is how my ``.prettierrc.json`` file looks like:

```json
{
   "trailingComma": "es5",
   "tabWidth": 4,
   "semi": false,
   "singleQuote": true
{
```









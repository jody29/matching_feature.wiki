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

I have decided to only use the format on safe setting. This means that every time I safe my file, the document will be formatted. This way I don't have to format my file manually. Below you can see my ``settings.json`` file

![Schermafbeelding 2021-03-07 om 23 32 53](https://user-images.githubusercontent.com/66092262/110257283-78e81200-7f9d-11eb-9179-ec182ff83698.png)


***


## Text Editors Extensions
To make the coding experience even better, it is also possible to install various extensions via the **Extensions Marketplace**.

I have decided to install the terminal extension for VS Code. This way i will have my terminal within my code editor, which means i won't have to switch between editor and terminal anymore.

![Schermafbeelding 2021-03-07 om 23 52 15](https://user-images.githubusercontent.com/66092262/110257915-4ab80180-7fa0-11eb-957c-f328e28d57ab.png)

***
## CLI

<img width="732" alt="Schermafbeelding 2021-03-11 om 15 38 43" src="https://user-images.githubusercontent.com/66092262/110803874-f2bf1a80-827f-11eb-9fae-aaf7d6c87c38.png">

### Prompt
For my prompt, i've decided to install spaceship-prompt. This is being showcased in the picture above. The advantage of this prompt is that I can always see in which directory I am and on which Github branch I am working on. It also showcases the package version and the Node.js version. Before I used this prompt line, I always had to use the ``git status`` command to see in which branch I am working in. Now I don't have to use that command anymore to see in which branch I am working in.

### Font and color
I have decided to make the font size of my CLI 2 points bigger. First it was 12pt and now it is 14pt. I think this works much better for me and it is easier to read. I also changed the text color to a bright green color. For me this stands out way more than the white text color. I also think it just looks nice.



***

## Linters and Formatters

### Linters
Before this project, I wasn't really known with any linters. So i decided to do some research in various linters. Linters are used to find any problems in your code. It also helps you to keep your code clean and consistent. It also saves you a lot of time when you forget one little thing that ruins your code.

I have founded four linters that I wanted to compare: ESLint, JSHint, JSLint, JSCS. Out of these four, ESLint is the most downloaded one. But I wanted to figure out what the pro's and the cons of each linter is. Below you can see a comparison chart of the four linters. For me it was clear that ESLint was the best linter to use, mostly because it is easy to understand. So I decided to install this linter and use it.

| ESLint                                                                                                | JSHint                                                                                           | JSLint                                                                                                  | JSCS                                                                                                                             |
|-------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
|:heavy_check_mark: Flexible: any rule can be toggled, and  many rules have extra settings that can  be tweaked           | :heavy_check_mark: Most settings can be configured                                                                  |:heavy_check_mark: Comes configured and ready to go                                                                        | :heavy_check_mark: Supports custom reporters, which can make it  easier to integrate with other tools                                               |
| :heavy_check_mark: Very extensible and has many plugins available                                                        | :heavy_check_mark: Supports a configuration file, making it  easier to use in larger projects                       | :x: JSLint doesn’t have a configuration file,  which can be problematic if you need to change  the settings | :heavy_check_mark: Presets and ready-made configuration files can  make it easy to set up if you follow one of the  available coding styles         |
| :heavy_check_mark: Easy to understand output                                                                             | :heavy_check_mark: Has support for many libraries out of the box, like jQuery, QUnit, NodeJS, Mocha, etc.           | :x: Limited number of configuration options,  many rules cannot be disabled                                 | :heavy_check_mark: Has a flag to include rule names in reports,  so it’s easy to figure out which rule is causing  which error                      |
| :heavy_check_mark: Includes many rules not available in other linters,  making ESLint more useful for detecting problems | :heavy_check_mark: Basic ES6 support                                                                                | :x: You can’t add custom rules                                                                              | :heavy_check_mark: Can be extended with custom plugins                                                                                              |
| :heavy_check_mark: Best ES6 support, and also the only tool to support   JSX                                             | :x: Difficult to know which rule is causing an error                                                 | :x: Undocumented features                                                                                   | :x: Only detects coding style violations. JSCS doesn’t  detect potential bugs such as unused variables, or  accidental globals, etc. |
| :heavy_check_mark: Supports custom reporters                                                                             | :x: Has two types of option: enforcing and relaxing.  This can make configuration slightly confusing | :x: Difficult to know which rule is causing which error                                                     | :x: Slowest of the four, but this is not a problem in  typical use                                                                   |
| :x: Some configuration required                                                                           | :x: No custom rule support                                                                           |                                                                                                         |                                                                                                                                  |
| :x: Slow, but not a hindrance                                                                             |                                                                                                  |                                                                                                         |                                                                                                                                  |

### Formatters
I've decided to do some research into formatters. Formatters are useful because it keeps your code clean and consistent. It's almost the same as a linter, but a formatter does it automatically for you instead of warning you. However, a formatter won't fix any syntax errors. I have come along 3 different formatters which are used the most: Beautify, Prettier and JS Refactor. I decided to take a closer look to these formatters.

| Prettier                                                                                                             | Beautify                                       | JS Refactor                       |
|----------------------------------------------------------------------------------------------------------------------|------------------------------------------------|-----------------------------------|
| Atom/VSCode package                                                                                                  | Atom/VSCode package                            | Atom/VSCode package               |
| Runs offline                                                                                                         | Runs offline                                   | Runs offline                      |
| Completely free                                                                                                      | Completely free                                | Completely free                   |
| Customizable                                                                                                         | Customizable                                   | Customizable                      |
| Open Source                                                                                                          | Open Source                                    | Open Source                       |
| Supports JavaScript,  TypeScript, Flow, JSX, JSON, CSS, SCSS, Less, HTML, Vue,  Angular, GraphQL, Markdown and  YAML | Supports JavaScript, JSON,  CSS, Sass and HTML | Supports Javascript, Vue and HTML |

Due to the fact that Prettier supports way more languages, I decided to use prettier as my formatter.






# How to use

In the 3D Viewport with object mode selected, latex2blender appears as a panel in the sidebar. Type "n" to open the sidebar.

### Simple example:

![](https://github.com/ghseeli/latex2blender/blob/master/Simple%20Example.gif)

### Preambles and Presets:

latex2blender gives the user the option to use a custom preamble for their LaTeX code in order to load extra packages or user defined LaTeX operators, commands, and macros. This, in combination with the presets functionality, provides the user with high degree of flexibility/reusability. If the user does not opt to use a custom preamble, their code will render using the [default preamble](https://github.com/ghseeli/latex2blender/blob/master/default_preamble.tex). (Note, if using the default preamble, the user does not need to do anything with the default preamble tex file. The link is simply there for reference.)

Below is an example of how to use a [custom preamble](https://github.com/ghseeli/latex2blender/blob/master/custom_preamble_example.tex) and the presets functionality to save user defined settings. In this example, `Preset2` uses a custom preamble, which contains a user defined operator `\DeclareMathOperator{\Z}{\mathbb{Z}}`. Therefore, if using `Preset2`, the user can enter `$\Z$` to render the symbol for the integers rather than entering the more verbose `$\mathbb{Z}$`.

![](https://github.com/ghseeli/latex2blender/blob/master/Using%20Presets%20Example.gif)
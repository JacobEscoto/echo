# Installation Guide

A complete guide on how to install and set up the echo theme for Micro.

## 1. Clone the repository

```bash
git clone https://github.com/JacobEscoto/echo.git
cd echo
```

## 2. Copy the theme file

```bash
cp echo.micro ~/.config/micro/colorschemes/
```

> [!IMPORTANT]
> Make sure you have the `~/.config/micro/colorschemes/` folder created; otherwise, create the folder.

## 3. Configure Micro

### Editing the Micro configuration file

Add the following to your `settings.json` file:

```json
{
   "colorscheme": "echo"
}
```

> [!TIP]
> If you can't find `settings.json` file, it is located in `~/.config/micro/`.

### Using the command prompt

Open the command prompt in Micro by pressing `Ctrl+E`, type `set colorscheme echo`, and press **Enter**.

## 4. Verify the Installation

Restart Micro or reload the configuration. If everything was installed correctly, Micro should start using the Echo theme.

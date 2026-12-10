# Installing Necessary Tools

[Windows](#windows)

[MacOS](#macos)

## Windows

This section walks you through using the `winget` package manager (Windows' default package manager that comes installed with Windows) to install the necessary tools you'll need to run the commands in the README (i.e. Git and NodeJS), if you don't already have them installed.

It also walks you through installing VS Code, but that is optional.

Once you've got through this section you can follow the How to Run instructions in the README.

### 1. Access your terminal (Admin mode)

Access your terminal by pressing `Windows Key + R` to open the Run Command, then typing `powershell`, then hitting `Control + Shift + Enter` to go to Powershell **Admin** mode.

### 2. Install VS Code (Optional)

<details>
<summary>
<em>You do not need to install VS Code if it's already installed. If <code>Get-Command code</code> shows that VS Code is already installed, or it is installed when you search for it, skip this step.</em><br><br>
</summary>

```powershell
winget install Microsoft.VisualStudioCode --source winget
```
</details>

### 3. Install Git

<details>
<summary>
<em>You do not need to install Git if it's already installed. If <code>Get-Command git</code> shows that git is already installed, skip this step.</em><br><br>
</summary>

```powershell
winget install Microsoft.Git --source winget
```

If this is your first time installing Git, you should also [configure Git](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup). The linked docs have quite a few setup commands that you should totally follow, but the actual important thing you need to do right now is configure your name and email (needed for you to make commits). **Replace the placeholders with your ACTUAL information**.

```powershell
git config --global user.name "First Last"
git config --global user.email youremail@example.com
```

</details>

### 4. Install NodeJS (includes `node` and `npm`)

<details>
<summary><em>
You do not need to install NodeJS and `npm` if they're already installed. If <code>Get-Command node</code> and <code>Get-Command npm</code> show that both are installed, skip this step.</em><br><br>
</summary>

`node` is the NodeJS runtime that lets you execute JavaScript outside a web browser. `npm` stands for Node Package Manager and lets you manage dependencies (installed libraries & packages) per-project through `package.json` files.

This command has you install the **Long-Term Support** version of NodeJS, which is more stable due to guaranteed support and bug fixes from the OpenJS foundation.

```powershell
winget install OpenJS.NodeJS.LTS --source winget
```
</details>

### 5. Configure PowerShell Execution Policy to run scripts

If you have not changed your Windows Execution Policy from the default one, you may get the following error when running `npm -v`:

<img width="1116" height="157" alt="Screenshot 2026-11-18 at 9 41 07 PM" src="https://github.com/user-attachments/assets/f66dbab2-a4fa-4f2a-836b-aff5b43542c9"/> <br>

You can go to the [link in the error message](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.6) to learn more about the Execution Policy in Windows Powershell if you're curious (it's basically like safety gloves).

<details>
<summary>
<strong>How to solve this problem?</strong><br>
</summary>

1. Confirm that this is in fact an issue with your execution policy. If the output is something like `Restricted` or `Undefined`, then the execution policy is likely the problem (you can't run scripts with those modes, and the `npm` installed by Winget is a PowerShell script (`.ps1` file)).

```powershell
Get-ExecutionPolicy
```

2. Set the execution policy to one that allows you to run scripts. `Bypass` or `RemoteUnsigned` should work.

```powershell
Set-ExecutionPolicy Bypass
```

**Now, `npm -v` should work!**
</details>

Now you're all done! Read the setup instructions in the README to finish project setup :)

## MacOS

This section walks you through installing Homebrew, Git, and NodeJS so that you have the prerequisite tools installed to follow the README setup instructions.

Once you've got through this section you can follow the How to Run instructions in the README.

### 1. Access your terminal

Access your terminal by pressing `Command + Space` to open Spotlight Search, then typing "Terminal" and opening the Terminal appliation.

### 2. Install Homebrew

[Homebrew](https://brew.sh/) is one of the most commonly used package managers for macOS (since Mac doesn't have a built-in one like Windows). Paste the official install command into your terminal and hit enter to run it:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 3. Install and Configure Git

Install [Git](https://git-scm.com/) using Homebrew.

```sh
brew install git
```

If this is your first time installing Git, you should also [configure Git](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup). The linked docs have quite a few setup commands that you should totally follow, but the actual important thing you need to do right now is configure your name and email (needed for you to make commits). **Replace the placeholders with your ACTUAL information**.

```powershell
git config --global user.name "First Last"
git config --global user.email youremail@example.com
```

### 4. Install NodeJS

Install [NodeJS](https://nodejs.org/en) using Homebrew.

```sh
brew install node
```

This will install the `node`, `npm`, `npx`, and `corepack` CLI tools. This project only uses `node` (Starts the NodeJS runtime) and `npm` (manages project dependencies and scripts).

Now you're all done! Read the setup instructions in the README to finish project setup :)


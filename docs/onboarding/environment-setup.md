# Development environment setup

This repository contains Markdown documentation, not an application. A basic setup needs Git, a GitHub account with the access appropriate to your contribution, and a text editor. A graphical Markdown preview and GitHub CLI are optional.

## Common requirements

- Install a current Git release from its official distribution source.
- Sign in to GitHub in a browser. Use SSH keys or a credential manager for Git authentication; do not put tokens in repository URLs or source files.
- Choose any editor that supports plain-text Markdown. Keep files UTF-8 encoded and use LF line endings where the editor allows it.
- If you install GitHub CLI (`gh`), authenticate using its documented secure login flow. It is optional for this documentation repository.
- Do not install project runtimes or dependencies solely for this repository.

## macOS

1. Open Terminal.
2. Check for Git:

   ```sh
   git --version
   ```

3. If Git is not installed, install Apple's Command Line Tools with `xcode-select --install`, or install Git from its official distribution. Follow the installer prompts.
4. Set your commit author name and email if they are not already configured:

   ```sh
   git config --global user.name "Your Name"
   git config --global user.email "your-verified-github-email@example.com"
   ```

   Use an email address you are comfortable associating with commits; GitHub also offers a private `noreply` address.
5. Clone the repository using the URL and authentication method you normally use:

   ```sh
   git clone https://github.com/NineTon9/community.git
   cd community
   ```

## Windows

1. Install Git for Windows from its official distribution. Git Bash is included; PowerShell also works.
2. Open Git Bash or PowerShell and verify:

   ```powershell
   git --version
   ```

3. Configure your commit identity if needed:

   ```powershell
   git config --global user.name "Your Name"
   git config --global user.email "your-verified-github-email@example.com"
   ```

4. Clone the repository:

   ```powershell
   git clone https://github.com/NineTon9/community.git
   Set-Location community
   ```

5. Use an editor configured to preserve UTF-8 Markdown and avoid introducing unrelated line-ending changes.

## Linux

1. Install Git using your distribution's trusted package manager. For example:

   ```sh
   # Debian or Ubuntu
   sudo apt install git
   # Fedora
   sudo dnf install git
   # Arch Linux
   sudo pacman -S git
   ```

2. Verify Git and configure your commit identity if needed:

   ```sh
   git --version
   git config --global user.name "Your Name"
   git config --global user.email "your-verified-github-email@example.com"
   ```

3. Clone the repository:

   ```sh
   git clone https://github.com/NineTon9/community.git
   cd community
   ```

Use your distribution's official documentation if package names or installation steps differ.

## Confirm your setup

From the repository directory:

```sh
git status
```

The working tree should be clean immediately after cloning. Create a topic branch before editing. See the [Git and GitHub guide](git-and-github.md).

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `git` is not recognized or found | Finish Git installation and open a new terminal |
| GitHub rejects authentication | Confirm repository access and credential-manager or SSH configuration; never paste credentials into chat or a commit |
| Unexpected line-ending-only changes | Check editor line-ending settings and Git configuration before staging |
| Markdown preview differs from GitHub | Check GitHub's supported Markdown syntax and relative link paths |


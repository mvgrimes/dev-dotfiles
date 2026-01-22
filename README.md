# Dotfiles for devcontainers

Simple dotfiles for use developing inside devcontainers

## Configuration

If you only specify the dotfiles repo, DevPod will clone your selected dotfiles
repository into the workspace, and will look into one of these locations to
find a script to setup the environment.

    install.sh
    install
    bootstrap.sh
    bootstrap
    script/bootstrap
    setup.sh
    setup
    script/setup

If none of the previous location are found, DevPod will just link every hidden
file (files starting with .) in the $HOME directory of the container.

At the moment, we are relying on the default behaviour of linking hidden files.

## Usage

For a particular workspace:

    devpod up ... --dotfiles https://github.com/mvgrimes/dev-dotfiles

For all workspace:

    devpod context set-options -o DOTFILES_URL=https://github.com/mvgrimes/dev-dotfiles

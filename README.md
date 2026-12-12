# <p align="center"> :man_dancing: WaiWai :dancer: </p>

<p align="center">
  <img width="1280" src="https://github.com/user-attachments/assets/ff940dce-3f30-45dd-ba3a-b0575a76e6a2" alt="Theme preview" />
</p>

> In Japanese, **wai wai** (usually written in katakana: **ワイワイ**) is an onomatopoeic expression that describes a lively, cheerful, or noisy gathering, such as group of people at a party or a festive crowd

*WaiWai* is a minimal zsh theme that greets you with a cute random emoji each time you open a new terminal session :hatching_chick:

It checks the current date for over 50 worldwide and national holidays, and if a match found, WaiWai choose one special emoji to celebrate this day with you.

With WaiWai, you'll never run into situations like "Sweet Moses, I forgot to light my menorah!" or "No one wish me a happy Pretzel day (╥﹏╥  )" - your terminal will always keep you in touch :ok_hand:

## :maracas: Features

- :heart_on_fire: **300+** emojis
- :confetti_ball: **50+** holidays & special events
- :calendar: Built-in calendar that handles everything
- :birthday: Birthday greetings! *(see the theme file)*
- :herb: Basic git status prompt

## :pushpin: Requirements

This theme (unlike many others) is completely [OMZ](https://ohmyz.sh)-independent.

You can happily use it with your Oh My Zsh setup if you want, but if you're a plain Z shell enjoyer, congrats: you won't need any extra steps to make all theme components work.

The only package strictly required for this theme is, oddly enough, [Zsh](https://linuxize.com/post/how-to-install-and-use-zsh-on-ubuntu).

## :hammer_and_wrench: Installation

WaiWai is designed as an optional component for my [dotfiles](https://github.com/kexiku/dotfiles) and works best in conjunction with some ready-made configs.

These dotfile packages are recommended to be used with WaiWai:

- :cat: Kitty
- :feather: Lilex
- :shell: Zsh

You can select only the needed packages from the dotfiles installation menu  
(see the [installation guide](https://github.com/kexiku/dotfiles) for details).

### :dna: Cloning

Once you set up dotfiles, clone this repository:

```sh
git clone https://github.com/kexiku/waiwai.git
```

### :link: Linking

This project uses stow-friendly folder structure, so you can easily symlink the theme file with the [Stow](https://www.gnu.org/software/stow/manual/stow.html#Introduction) utility.

First, make sure the themes directory exists to avoid conflicts with other Zsh themes:

```sh
mkdir -p ~/.config/zsh/themes
```

Then, you can safely stow the theme:

```sh
stow waiwai
```

### :mag_right: Sourcing

Both Oh My Zsh and the suggested Zsh dotfiles use `ZSH_THEME` environment variable to determine which theme will be sourced in all interactive shell instances.

To enable the WaiWai theme, edit this variable in your `.zshrc` file:

```sh
ZSH_THEME="waiwai"
```

Finally, restart the shell:

```sh
exec zsh
```

Hurray, WaiWai is your theme now! :tada:

## :bone: Standalone installation

If you prefer bare bone setup, follow these steps to install WaiWai independently:

```sh
# Clone the repo:
git clone https://github.com/kexiku/waiwai.git

# Symlink the theme file to the themes directory
# (assuming that your themes directory is $ZDOTDIR/themes):
ln -s $(realpath ./waiwai/waiwai.zsh.theme) "$ZDOTDIR/themes/waiwai.zsh-theme"

# Add this line to .zshrc:
source "${ZDOTDIR:-$HOME/.config/zsh}/themes/waiwai.zsh-theme"

# Restart Zsh:
exec zsh
```

## :bulb: Credits

- :poop: [Random emoji](https://gist.github.com/oshybystyi/2c30543cd48b2c9ecab0) - Core idea
- :beer: [Bira](https://github.com/ohmyzsh/ohmyzsh/blob/master/themes/bira.zsh-theme) - Basic layout
- :lotus: [Refined](https://github.com/ohmyzsh/ohmyzsh/blob/master/themes/refined.zsh-theme) - Format string reference ("Cheat sheet")

## :scroll: License

This project is licensed under the MIT license, see [`LICENSE`](./LICENSE) for details.

### <p align="center"> 𓆩♡𓆪 </p>

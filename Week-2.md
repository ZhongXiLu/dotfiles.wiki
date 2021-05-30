# Week 2
> [Browse repo at this point]()

## Bootstrapping 👢

Of course when creating a dotfiles repo, a common thing to do is also create some sort of bootstrap script that installs and configures your tools and apps. Yadm allows you to define a starting script at `.config/yadm/bootstrap` which will run when you run `yadm bootstrap`. Knowing this, I started creating a bunch of different bootstrap scripts (you can split them too and define them in `.config/yadm/bootstrap.d/`):

- [brew.sh](https://github.com/ZhongXiLu/dotfiles/blob/master/.config/yadm/brew.sh): installs Homebrew and packages
- [discrete-scroll.sh](https://github.com/ZhongXiLu/dotfiles/blob/master/.config/yadm/bootstrap.d/discrete-scroll.sh): installs [Discrete Scroll](https://github.com/emreyolcu/discrete-scroll) (removes the scrolling acceleration)
- [iterm2.sh](https://github.com/ZhongXiLu/dotfiles/blob/master/.config/yadm/bootstrap.d/iterm2.sh): configures iTerm2
- [oh-my-zsh.sh](https://github.com/ZhongXiLu/dotfiles/blob/master/.config/yadm/bootstrap.d/oh-my-zsh.sh): installs oh-my-zsh and configures it
- [sdkman.sh](https://github.com/ZhongXiLu/dotfiles/blob/master/.config/yadm/bootstrap.d/sdkman.sh): installs [SDKMAN!](https://sdkman.io/), configures it and install some Java versions
- [subl.sh](https://github.com/ZhongXiLu/dotfiles/blob/master/.config/yadm/bootstrap.d/subl.sh): configures Sublime Text

## Init script

Apart from the bootstrapping, I also added an `init.sh` script to the repo. This is for when you're on a fresh system and don't have Homebrew and yadm installed. As a consequence, you can install everything with just one command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/ZhongXiLu/dotfiles/master/init.sh)"
```
## .config

I used to store some configuration files in `Library/` and `.oh-my-zsh`, but this would make installing stuff harder, since the directories already exists and the installation might fail because of this. In addition, it might be better to have everything in one directory, namely `.config/`. So I moved all the configuration files to this directory as well. This might also benefit bootstrapping in other environments (Linux/Windows) if I wanted to do this in the future.

## TODO's (for next week)

- More bootstrap scripts
    - Discord (and BetterDiscord)
    - macOS preferences (use [.macos](https://github.com/mathiasbynens/dotfiles/blob/master/.macos) as reference)
- Create new ssh keys and store these as well (in archive)
- Check [yabai](https://github.com/koekeishiya/yabai)
- Check ubersicht (widgets)
- Continue customizing

---

[Next week]()

---

## Screenshot

I changed the zsh prompt to be an arrow too 😉.

![](https://i.imgur.com/QhCdsxK.png)


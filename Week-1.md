# Week 1
> [Browse repo at this point](https://github.com/ZhongXiLu/dotfiles/tree/53af5d87c1e342026f52c5daa4960f2569eb64b1)

## Finding a starting point

So, how do you start creating your own dotfiles repo? 🤔 Well, let's start googling first! The first site that I stumbled upon was this site: [https://dotfiles.github.io/](https://dotfiles.github.io/) and in fact, it is a pretty decent starting point and it lists some decent resources for you to read. However, since there were so many, I didn't know where to start and which one I should read and follow. 😕

I couldn't really find a good tutorial, so I switched my focus on finding a good dotfiles manager (after I saw that these exists). The most popular ones are listed on this site too: [https://dotfiles.github.io/utilities/](https://dotfiles.github.io/utilities/). I clicked on the first one ([dotbot](https://github.com/anishathalye/dotbot)), but it looked a bit complicated, you have to create a [config file](https://github.com/anishathalye/dotbot#full-example) etc., so I continued my search and the next candidate was [chezmoi](https://github.com/twpayne/chezmoi) 🥖. This too seemed a bit complicated and one thing that threw me off was that the dotfiles were names `dot_*`. From an external point of view, this may seem confusing and if I were to change to another dotfiles manager, this would complicate stuff too. Oh yeah, they list a good comparison between managers too, so if you're looking for one, check [their comparison](https://www.chezmoi.io/docs/comparison/) out (maybe a bit biased of course)!

## Final choice

From this comparison, one caught my eye, namely [yadm](https://github.com/TheLocehiliosan/yadm). And yes, this one was indeed a good choice and got all the features that I was looking for:
- **Beginner friendly**: their cli tool just functions like a normal git, so as they say, if you know git, you already know how to work with yadm. For example, you would do something like:
```bash
yadm add .zshrc
yadm commit -m "Added .zshrc"
yadm push
```
- **Lightweight**: Very simple installation (`brew install yadm`) and I believe, it is just a simple bash script.
- **Readability**: Different from chezmoi, yadm just works with the actual files, making it more readable and simple. The configuration files are pretty simple and straightforward too.
- **Encryption**: I wanted to have some kind of encryption too, so I could store some sensitive files (tokens, ip addresses in aliases, ssh keys, email addresses, etc.) and yadm allows you to encrypt all these files and store it in an archive which you can encrypt/decrypt with just one simple password.

## Insipiration

Before I wanted to commit something, I first wanted to customize some things (that was my initial goal: to create my first rice). Looking back at [r/unixporn](https://www.reddit.com/r/unixporn/) to get some inspiration, I queried all the posts that were for macOS. Apparently, most of the macOS setups use [yabai](https://github.com/koekeishiya/yabai) (a window manager), so I used this to find all the top posts for macOS: [reddit query](https://www.reddit.com/r/unixporn/search?q=yabai&restrict_sr=1&sort=top).

🎨 Two of my favorite posts that I found:
- [[aqua/yabai] A fun & colorful rice to brighten my home-bound days](https://www.reddit.com/r/unixporn/comments/jupmda/aquayabai_a_fun_colorful_rice_to_brighten_my/)
- [[yabai] Pink](https://www.reddit.com/r/unixporn/comments/kssnqs/yabai_pink/)

## Customization

#### iTerm2

Looking at the tools and stuff that they use, I first noticed that I should probably switch to a different terminal. I have been using the default Terminal app that comes with macOS, but I decided to switch to [iTerm2](https://iterm2.com/) and slammed a color scheme on it ([Argonaut](https://raw.githubusercontent.com/mbadolato/iTerm2-Color-Schemes/master/schemes/Argonaut.itermcolors) with custom background color #161315 [got it from the [[yabai] Pink](https://www.reddit.com/r/unixporn/comments/kssnqs/yabai_pink/) post]).

#### Zsh

Another major change that I wanted to make was switching from bash to zsh. Zsh seems unanimously better than bash, so it seemed like a worthy upgrade. 

> As a side note, I used to store my configuration (very minimal) in a [gist](https://gist.github.com/ZhongXiLu/b9adce91da5eee5d56aea0e4bae90f34) and the reason why I kept using bash was that my terminal prompt that I used was only compatible with bash, so I never switch to zsh (pretty dumb reason imo). The `export PS1=...` doesn't work with zsh...

People tend to use [oh-my-zsh](https://github.com/ohmyzsh/ohmyzsh) (zsh framework), so I started using that too and added some initial plugins too (just some autocompletion stuff). While at it, I finally migrated my lovely bash prompt to a zsh prompt ➡️.

#### CLI tools

Back to the reddit posts, people were showcasing a lot of cli tools as well, so I naturally started copying them and installing a bunch of random tools. Of course, a lot of them were actually really useful and I use them everyday now!

🧰 Some cli tools that I installed:
- [bat](https://github.com/sharkdp/bat): cat with syntax highlighting (and some extra neat features)
- [exa](https://github.com/ogham/exa): ls with some extra features
- [hstr](https://github.com/dvorka/hstr): cli interface to search your command history
- [lf](https://github.com/gokcehan/lf): file browser in your terminal (**highly recommended**)
- [neofecth](https://github.com/dylanaraps/neofetch/): output your system information in the terminal (must have if you want to showcase your rice 😉)
- and more...

## First commits

So, using yadm I made my first commits to save all the configurations on GitHub. Most of the commits are pretty straightforward, just adding the dotfiles to the repo:
- Added `.zshrc`
- Added `.aliases` (I have some sensitive aliases, containing ip addresses I probably shouldn't list publicly, so I split the aliases and encrypted the sensitive part)
- Added sensitive files
- Added most directories in `.config`
- Added my zsh theme (basically contains the configuration for my zsh prompt)
- Added iTerm2 configuration (`.plist` file)
- Added Sublime Text configuration
- Added `Brewfile` (**Note**: I learned that you could actually install most GUI apps with Homebrew cask too, so I listed them here as well)

## TODO's (for next week)

- Create bootstrap scripts
- Continue customizing

---

[Next week](https://github.com/ZhongXiLu/dotfiles/wiki/Week-2)

---

## Screenshot

![](https://i.imgur.com/vyyxrvL.png)


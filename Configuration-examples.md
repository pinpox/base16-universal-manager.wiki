#### alacritty
- Repo: https://github.com/aarowill/base16-alacritty

Example configuration:

```yaml
alacritty:
  enabled: true
  files:
    default:
      path: ~/.config/alacritty/alacritty.yml
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```

Replace the theme definition in the Alacritty config file by:

```
# <<<<<<<<<<
# >>>>>>>>>>
```

#### amfora
- Repo: https://github.com/jo1gi/base16-amfora

Example configuration:
```yaml

//TODO

```

#### binary-ninja
- Repo: https://github.com/evanrichter/base16-binary-ninja

Example configuration:
```yaml

//TODO

```
#### blink
- Repo: https://github.com/niklaas/base16-blink.git

Example configuration:
```yaml

//TODO

```
#### c_header
- Repo: https://github.com/m1sports20/base16-c_header

Example configuration:
```yaml

//TODO

```
#### concfg
- Repo: https://github.com/h404bi/base16-concfg

Example configuration:
```yaml

//TODO

```
#### conemu
- Repo: https://github.com/martinlindhe/base16-conemu

Example configuration:
```yaml

//TODO

```
#### console2
- Repo: https://github.com/AFulgens/base16-console2

Example configuration:
```yaml

//TODO

```

#### consolez
- Repo: https://github.com/AFulgens/base16-consolez

Example configuration:
```yaml

//TODO

```

#### crosh
- Repo: https://github.com/philj56/base16-crosh

Example configuration:
```yaml

//TODO

```
#### dunst
- Repo: https://github.com/khamer/base16-dunst

Example configuration:
```yaml
dunst:
  enabled: true
  files:
    default:
      path: ~/.config/dunst/dunstrc
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```

#### dwm
- Repo: https://github.com/dgmulf/base16-dwm

Example configuration:
```yaml

//TODO

```

#### emacs
- Repo: https://github.com/belak/base16-emacs

Example configuration:
```yaml

//TODO

```

#### everything
- Repo: https://github.com/spitfire05/base16-everything

Example configuration:
```yaml

//TODO

```

#### frescobaldi
- Repo: https://github.com/rkubosz/base16-frescobaldi

Example configuration:
```yaml

//TODO

```

#### foot
- Repo: https://codeberg.org/dnkl/foot

Example configuration:
```yaml
foot:
  enabled: true
  files:
    default-256:
      path: ~/.config/foot/foot.ini
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```
#### fzf
- Repo: https://github.com/fnune/base16-fzf

Example configuration:
```yaml
fzf:
  enabled: true
  files:
    default:
      path: ~/.fzf-base16.sh
      mode: rewrite
```
Then add the line `source $HOME/.fzf-base16.sh` to your bash, zsh, etc.

#### gnome-terminal
- Repo: https://github.com/aarowill/base16-gnome-terminal

Example configuration:
```yaml

//TODO

```
#### godot
- Repo: https://github.com/Calinou/base16-godot

Example configuration:
```yaml

//TODO

```

#### gtk-flatcolor
- Repo: https://github.com/Misterio77/base16-gtk-flatcolor

Example configuration:
```yaml

//TODO

```

#### gtk2
- Repo: https://github.com/dawikur/base16-gtk2

Example configuration:
```yaml

//TODO

```

#### hexchat
- Repo: https://github.com/Diablo-D3/base16-hexchat

Example configuration:
```yaml

//TODO

```

#### highlight
- Repo: https://github.com/bezhermoso/base16-highlight

Example configuration:
```yaml

//TODO

```

#### highlightjs
- Repo: https://github.com/highlightjs/base16-highlightjs

Example configuration:
```yaml

//TODO

```

#### html-preview
- Repo: https://github.com/chriskempson/base16-html-preview

Example configuration:
```yaml

//TODO

```

#### hugo
- Repo: https://github.com/yawpitch/base16-hugo

Example configuration:
```yaml

//TODO

```

#### i3
- Repo: https://github.com/khamer/base16-i3

Example configuration:
```yaml
i3:
  enabled: true
  hook: i3-msg 'restart'
  files:
    default:
      path: ~/.config/i3/config
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```
i3 cannot include files, the colors have to be set in the main configuration file.

#### i3status
- Repo: https://github.com/Eluminae/base16-i3status

Example configuration:
```yaml

//TODO

```

#### i3status-rust
- Repo: https://github.com/mystfox/base16-i3status-rust

Example configuration:
```yaml

//TODO

```
#### iterm2
- Repo: https://github.com/martinlindhe/base16-iterm2

Example configuration:
```yaml

//TODO

```
#### jetbrains
- Repo: https://github.com/adilosa/base16-jetbrains

Example configuration:
```yaml

//TODO

```
#### joe
- Repo: https://github.com/jjjordan/base16-joe

Example configuration:
```yaml

//TODO

```
#### kakoune
- Repo: https://github.com/aprilarcus/base16-kakoune

Example configuration:
```yaml

//TODO

```
#### kitty
- Repo: https://github.com/kdrag0n/base16-kitty

Example configuration:
```yaml
kitty:
  enabled: true
  files:
    default:
      path: ~/.config/kitty/kitty.conf
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```

Replace the theme defition in the Kitty config file with:
```
# <<<<<<<<<<
# >>>>>>>>>>
```

#### konsole
- Repo: https://github.com/cskeeters/base16-konsole

Example configuration:
```yaml
konsole:
  enabled: true
  files:
    default:
      path: ~/.local/share/konsole/base16.colorscheme
      mode: rewrite
```

Then select the theme under appearance in profile settings.

#### luakit
- Repo: https://github.com/twnaing/base16-luakit

Example configuration:
```yaml

//TODO

```

#### mako
- Repo: https://github.com/Eluminae/base16-mako

Example configuration:
```yaml
mako:
  enabled: true
  hook: makoctl reload
  files:
    default:
      path: ~/.config/mako/config
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```
#### mintty
- Repo: https://github.com/iamthad/base16-mintty

Example configuration:
```yaml

//TODO

```
#### monodevelop
- Repo: https://github.com/netpyoung/base16-monodevelop

Example configuration:
```yaml

//TODO

```

#### nvim
- Repo: https://github.com/wincent/base16-nvim

Example configuration:
```yaml
nvim:
  enabled: true
  files:
    default:
      path: ~/.config/nvim/colors/base16.lua
      mode: replace
      start_marker: '-- <<<<<<<<<<'
      end_marker: '-- >>>>>>>>>>'
```

Then:

- Add `colorscheme base16` to your nvim config. Also add let base16colorspace=256 before calling the colorscheme command if [you have a 256 colorspace](https://github.com/chriskempson/base16-vim#256-colorspace).
- Create a ~/.config/nvim/colors/base16.**lua** file with the base16-universal-manager markers and the following command at the end of the file: `vim.g.colors_name = "base16"`.

#### polybar
- Repo: https://github.com/Misterio77/base16-polybar

Example configuration:
```yaml

//TODO

```

#### prism
- Repo: https://github.com/atelierbram/base16-prism

Example configuration:
```yaml

//TODO

```
#### prompt-toolkit
- Repo: https://github.com/memeplex/base16-prompt-toolkit

Example configuration:
```yaml

//TODO

```
#### putty
- Repo: https://github.com/abravalheri/base16-putty

Example configuration:
```yaml

//TODO

```
#### pygments
- Repo: https://github.com/mohd-akram/base16-pygments

Example configuration:
```yaml

//TODO

```
#### pywal
- Repo: https://github.com/metalelf0/base16-pywal

Example configuration:
```yaml

//TODO

```

#### qownnotes
- Repo: https://github.com/themix-project/base16-template-qOwnNotes

Example configuration:
```yaml

//TODO

```

#### qtcreator
- Repo: https://github.com/ilpianista/base16-qtcreator

Example configuration:
```yaml

//TODO

```
#### qutebrowser
- Repo: https://github.com/theova/base16-qutebrowser

Example configuration:

```yaml
qutebrowser:
  enabled: true
  files:
    default:
    path: ~/.config/qutebrowser/theme.py
    mode: rewrite
```

Example qutebrowser configuration:

```python
config.source('theme.py')
```

#### radare2
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### rofi
- Repo: https://gitlab.com/0xdec/base16-rofi

Example configuration:
```yaml
rofi:
  enabled: true
  files:
    default:
      path: ~/.config/rofi/base16-theme.rasi
      mode: rewrite
```
In the `~/.config/rofi/config.rasi` file, add:
```
configuration {
  theme: "~/.config/rofi/base16-theme.rasi";
}
```
#### shell
- Repo: https://github.com/chriskempson/base16-shell

Example configuration:
```yaml
shell:
  enabled: true
  files:
    default:
      path: ~/.base16_theme
      mode: rewrite
```
For bash: in `~/.bashrc`, add:
```bash
[ -f ~/.base16_theme ] && . ~/.base16_theme
```
If you use the fish shell: in `~/.config/fish/config.fish`, add:
```fish
if status --is-interactive; and status --is-login
    [ -f ~/.base16_theme ] && eval sh '"'(realpath ~/.base16_theme)'"'
end
```
#### scide
- Repo: https://github.com/brunoro/base16-scide

Example configuration:
```yaml

//TODO

```
#### st
- Repo: https://github.com/dgmulf/base16-st

Example configuration:
```yaml

//TODO

```
#### stumpwm
- Repo: https://github.com/tpine/base16-stumpwm

Example configuration:
```yaml

//TODO

```
#### styles
- Repo: https://github.com/samme/base16-styles

Example configuration:
```yaml

//TODO

```

#### sway
- Repo: https://github.com/rkubosz/base16-sway

Example configuration:
```yaml
sway:
  enabled: true
  hook: swaymsg reload
  files:
    colors:
      path: ~/.config/sway/theme.conf
      mode: rewrite
```

Add into sway config:
```
include theme.conf

# Basic color configuration using the Base16 variables for windows and borders.
# Property Name         Border  BG      Text    Indicator Child Border
client.focused          $base05 $base0D $base00 $base0D $base0D
client.focused_inactive $base01 $base01 $base05 $base03 $base01
client.unfocused        $base01 $base00 $base05 $base01 $base01
client.urgent           $base08 $base08 $base00 $base08 $base08
client.placeholder      $base00 $base00 $base05 $base00 $base00
client.background       $base07
```

If you use statusbar, add the following into the bar section:
```
colors {
    background $base00
    separator  $base01
    statusline $base04

    # State             Border  BG      Text
    focused_workspace   $base05 $base0D $base00
    active_workspace    $base05 $base03 $base00
    inactive_workspace  $base03 $base01 $base05
    urgent_workspace    $base08 $base08 $base00
    binding_mode        $base00 $base0A $base00
}
```


#### terminator
- Repo: https://github.com/Schnouki/base16-terminator

Example configuration:
```yaml

//TODO

```

#### telegram-desktop
- Repo: TODO

Example configuration:
```yaml

//TODO

```
#### termite
- Repo: https://github.com/khamer/base16-termite

Example configuration:
```yaml
termite:
  enabled: true
  hook: killall -USR1 termite
  files:
    default:
      path: ~/.config/termite/config
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```
#### termux
- Repo: https://github.com/kdrag0n/base16-termux

Example configuration:
```yaml

//TODO

```

#### textadept
- Repo: https://github.com/rgieseke/base16-textadept

Example configuration:
```yaml

//TODO

```

#### textmate
- Repo: https://github.com/chriskempson/base16-textmate

Example configuration:
```yaml

//TODO

```

#### tilix
- Repo: https://github.com/karlding/base16-tilix

Example configuration:
```yaml

//TODO

```

#### tmux
- Repo: https://github.com/mattdavis90/base16-tmux

Example configuration:
```yaml

//TODO

```

#### vim
- Repo: https://github.com/chriskempson/base16-vim

Example configuration:
```yaml
vim:
  enabled: true
  files:
    default:
      path: ~/.vim/colors/base16.vim
      mode: replace
      start_marker: '" <<<<<<<<<<'
      end_marker: '" >>>>>>>>>>'
```

Then:
* Add `colorscheme base16` to your vim config. Also add `let base16colorspace=256` before calling the colorscheme command if [you have a 256 colorspace](https://github.com/chriskempson/base16-vim#256-colorspace).
* Create a `~/.vim/colors/base16.vim` file with the base16-universal-manager markers and the following command at the end of the file: `let g:colors_name="base16"`.

#### vim-airline-themes
- Repo: https://github.com/dawikur/base16-vim-airline-themes

Example configuration:
```yaml

//TODO

```

#### vimiv
- Repo: https://github.com/karlch/base16-vimiv

Example configuration:
```yaml

//TODO

```

#### vis
- Repo: https://github.com/pshevtsov/base16-vis

Example configuration:
```yaml

//TODO

```
#### vscode
- Repo: https://github.com/golf1052/base16-vscode

Example configuration:
```yaml

//TODO

```

#### waybar
- Repo: https://github.com/mnussbaum/base16-waybar

Example configuration:
```yaml

//TODO

```

#### windows-command-prompt
- Repo: https://github.com/iamthad/base16-windows-command-prompt

Example configuration:
```yaml

//TODO

```
#### windows-terminal
- Repo: https://github.com/wuqs-net/base16-windows-terminal

Example configuration:
```yaml

//TODO

```

#### wmaker
- Repo: https://github.com/d-torrance/base16-wmaker

Example configuration:
```yaml

//TODO

```

#### wofi
- Repo: https://git.sr.ht/~knezi/base16-wofi

Example configuration:
```yaml

//TODO

```

#### xcode
- Repo: https://github.com/kreeger/base16-xcode

Example configuration:
```yaml

//TODO

```
#### xfce4-terminal
- Repo: https://github.com/afq984/base16-xfce4-terminal

Example configuration:
```yaml

//TODO

```
#### xresources
- Repo: https://github.com/chriskempson/base16-xresources

Example configuration:
```yaml
xresources:
  enabled: true
  # Replace <username> with your username. '~/' doesn't work here
  hook: xrdb -load /home/<username>/.Xresources
  files:
    default:
      path: ~/.Xresources.d/colors
      mode: rewrite
```
#### xshell
- Repo: https://github.com/h404bi/base16-xshell

Example configuration:
```yaml

//TODO

```
#### zathura
- Repo: https://github.com/HaoZeke/base16-zathura

Example configuration:
```yaml
zathura:
  enabled: true
  files:
    default:
      path: ~/.config/zathura/zathurarc
      mode: replace
      start_marker: "# <<<<<<<<<<"
      end_marker: "# >>>>>>>>>>"
```

Add these lines to your zathurarc file:

```
# <<<<<<<<<<
# >>>>>>>>>>
```

If you want to use the recolor options then you will have to replace `default`
with `recolor` in the config.

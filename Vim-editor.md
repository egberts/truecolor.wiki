There are four settings in Vimscript that needs to be added AND deleted:

Vim 9 colorscheme (in `/usr/share/vim/vim90/colors` and `~/.vim/colors`) has the primary responsibility of declaring the `&background` variable.

Delete the following from your `/.vimrc`, et. al.

    set background=dark

Add the following to your `/.vimrc`:

```vimscript
" colorscheme should be responsible for the background setting variable
" If your favorite colorscheme could NOT mucks with background setting, 
" clear it here:
"     set background&

if &t_RB is v:null
  " We want to know if we are unable to work with terminal emulator having
  " support for transparent background.
  echom "Transparent background is null"
" else
"   echom printf("Background is %s", &t_RB)
endif

" Old TrueColor/256-color support for older terminal emulator/emulated-apps
if has('termguicolors')
  " Vim has compiled-in GUI color support
  " echom "Has termguicolors"
  if $TERM == "xterm-color" || $TERM == "xterm-16color" || $TERM == "xterm-88color"
    " echom printf("termguicolors : '%s'", &termguicolors)
    set termguicolors
  elseif $TERM == "xterm-256color" || $TERM == "xterm+256color"
    " TERM=xterm+256color is for macos/MacOS/OSX
    " echom "\$TERM has xterm-256color"
    " Deal with bad combo of xterm-256color AND COLORTERM=truecolor
    if $COLORTERM == "truecolor" || $COLORTERM == "24bit"
      " `=24bit` was originally used by KiTTY/iTerm2, no longer.
      " echom "\$COLORTERM has truecolor"
      if ! &termguicolors
        " echom printf("termguicolors : '%s'", &termguicolors)
        " if it has the `termguicolors` option, then 
        "
        " Activate GUI attributes `guifg` and `guibg`
        " Requires a ISO-8613-3 compatible terminal.
        set termguicolors
      endif
    endif
  elseif $TERM == "xterm-truecolor" 
    " Rare TERM setting
    " echom "\$TERM has xterm-truecolor"
      " Requires a ISO-8613-3 compatible terminal.
    set termguicolors
  endif
endif

"##############################################
"  In vimcrc,
"  Do not use `let TERM=xterm`
"  Try not use `let background=dark`
"  Do not use `set t_Co=` unless terminal is dumb
"##############################################

" VIM colors script file has the primary responsibility for 
" the `&background` assignment, and not the `vimrc` file(s), 
" and not the Vim syntax (`~/.vim/syntax/*`)
"
" If and only if you are NOT using a colorscheme (thus
" not using any file in `vim/colors/*`, just `default`), 
" then you would set the `let background='dark'`
" or `let background='light'` below:

"""" let background='dark'

"##############################################
"# Order of settings for any-bit Colors
"#   0. &t_XXXX settings
"#   1. $TERM, only if !len($TERM) or empty($TERM)
"#   2. background=dark (try and avoid this always)
"#   3. `let g:impact_transbg=1` (only for `colorscheme impact3`)
"#   4. colorscheme (or 'colo')
"#   5. set t_Co=256 (if no $TERM is found or 'dumb')
"##############################################
"
" KiTTY-Python recommends the following:
" (from https://sw.kovidgoyal.net/kitty/faq/)
" Mouse support
set mouse=a
if ! has('nvim')
    " NeoVim Vim specific commands
    set ttymouse=sgr
    set balloonevalterm
endif
" Styled and colored underline support
let &t_AU = "\e[58:5:%dm"
let &t_8u = "\e[58:2:%lu:%lu:%lum"
" t_Us = underdouble
let &t_Us = "\e[4:2m"
" t_Cs = undercurl
let &t_Cs = "\e[4:3m"
" t_ds = underdotted
let &t_ds = "\e[4:4m"
" t_Ds = underdashed
let &t_Ds = "\e[4:5m"
" t_Ce = reset undercurl, underdotted, underdashed, underdouble
let &t_Ce = "\e[4:0m"
" Strikethrough
let &t_Ts = "\e[9m"
let &t_Te = "\e[29m"
" Truecolor support
let &t_8f = "\e[38;2;%lu;%lu;%lum"
let &t_8b = "\e[48;2;%lu;%lu;%lum"
let &t_RF = "\e]10;?\e\\"
let &t_RB = "\e]11;?\e\\"
" Bracketed paste
let &t_BE = "\e[?2004h"
let &t_BD = "\e[?2004l"
let &t_PS = "\e[200~"
let &t_PE = "\e[201~"
" Cursor control
let &t_RC = "\e[?12$p"
let &t_SH = "\e[%d q"
let &t_RS = "\eP$q q\e\\"
let &t_SI = "\e[5 q"
let &t_SR = "\e[3 q"
let &t_EI = "\e[1 q"
let &t_VS = "\e[?12l"
" Focus tracking
let &t_fe = "\e[?1004h"
let &t_fd = "\e[?1004l"
execute "set <FocusGained>=\<Esc>[I"
execute "set <FocusLost>=\<Esc>[O"
" Window title
let &t_ST = "\e[22;2t"
let &t_RT = "\e[23;2t"
" KiTTY-Python recommends the above^^^

" vim hardcodes background color erase even if the terminfo file does
" not contain bce. This causes incorrect background rendering when
" using a color theme with a background color in terminals such as
" kitty, xterm, konsole, gnome-terminal, xfce4-terminal, iterm2, 
" roxterm – on both Linux and OS X, also with gvim and macvim that 
" do not support background color erase.
let &t_ut=''

" These settings must be placed before setting the colorscheme. It is also important that the value of the vim term variable is not changed after these settings.

" Switch syntax highlighting on when the terminal has colors or when using the
" GUI (which always has colors).
"
let current_scheme = get(g:, 'color-name', 'default')
" echom printf("  current_scheme is: '%s'", current_scheme)

"set background=dark
if &background ==# "light"
  highlight Comment ctermfg=darkblue guifg=darkblue
else
  highlight Comment ctermfg=lightblue guifg=lightblue
endif

" 
if g:current_scheme is v:null
  echom current-scheme is empty
else
  if has('nvim-0.10')
    colorscheme vim
  else
    colorscheme default
  endif
endif

" Check if terminal has absolute NO color SUPPORT
let dumb_terminal_color=16
if &t_Co is v:null
  echom "Dumb terminal; t_Co is undefined"
  if &dumb_terminal_color >= 256
    echom "dumb_terminal >= 256"
    if has("terminfo")
      set t_AB=<Esc>[%?%p1%{8}%<%t25;%p1%{40}%+%e5;%p1%{32}%+%;%dm
      set t_AF=<Esc>[%?%p1%{8}%<%t22;%p1%{30}%+%e1;%p1%{22}%+%;%dm
    else
      set t_AB=<Esc>[48;5;%dm
      set t_AF=<Esc>[38;5;%dm
    endif
  elseif &dumb_terminal_color >= 16
      echom "dumb_terminal >= 16"
      if has("terminfo")
        set t_Co=16
        set t_AB=<Esc>[%?%p1%{8}%<%t%p1%{40}%+%e%p1%{92}%+%;%dm
        set t_AF=<Esc>[%?%p1%{8}%<%t%p1%{30}%+%e%p1%{82}%+%;%dm
      else
        set t_Co=16
        set t_Sf=<Esc>[3%dm
        set t_Sb=<Esc>[4%dm
      endif
  elseif &dumb_terminal_color >= 8
    echom "dumb_terminal >= 8"
    if &term =~ "xterm"
      if has("terminfo")
        set t_Co=8
        set t_Sf=<Esc>[3%p1%dm
        set t_Sb=<Esc>[4%p1%dm
      else
        set t_Co=8
        set t_Sf=<Esc>[3%dm
        set t_Sb=<Esc>[4%dm
      endif
    endif
  endif
else
  " terminal does have color support (via existing &t_Co variable)
  if str2nr(&t_Co) > 2 || has("gui_running")
    if str2nr(&t_Co) >= 256
    elseif str2nr(&t_Co) >= 255
    elseif str2nr(&t_Co) >= 128
    elseif str2nr(&t_Co) >= 127
    elseif str2nr(&t_Co) >= 88
    elseif str2nr(&t_Co) >= 16
    elseif str2nr(&t_Co) >= 15
    elseif str2nr(&t_Co) >= 8
    elseif str2nr(&t_Co) >= 7
    elseif str2nr(&t_Co) > 2
    endif
  endif
endif

"##############################################
"# Order of settings for any-bit Colors
"#   0. &t_XXXX settings
"#   1. $TERM, only if !len($TERM) or empty($TERM)
"#   2. background=dark (try and not do this)
"#   3. let g:impact_transbg=1 (only for `colorscheme impact3`)
"#   4. colorscheme (or 'colo')
"#   5. `set t_Co=XX` (if no $TERM is found or 'dumb')
"##############################################
hi clear
if exists("syntax_on")
    syntax reset
endif

" check Vim's syntax OPTION if built-in or not
if !has("syntax") || &compatible
  echohl ErrorMsg
  echomsg "vim-synstax requires the +syntax features"
  echohl None
  finish
else
  " Revert with ":syntax off".
  " Enable syntax highlighting
  " `syntax on` or `syntax enable` MUST be done BEFORE `set background=`
  syntax on
```

# Details

## `$TERM`

Setting $TERM in the shell profile is generally a bad idea, since you may wish to use different terminals. It is preferable to add it to .Xdefaults (or similar file read by X applications):

XTerm*termName:         xterm-256color


## `t_Co`

Also, if the terminfo file is correct, there's no need to set 't_Co' in Vim. It will ask the terminal for that value. 

## Saving Colors for Vimscripting

Copy the following script into Vim, save the file, then enter :so % to source the script. Enter one of the following commands to create a color test script, and to execute that script:

    For a console or terminal Vim, enter the command :VimColorTest
    For gvim, enter the command :GvimColorTest

```vim
" Color test: Save this file, then enter ':so %'
" Then enter one of following commands:
"   :VimColorTest    "(for console/terminal Vim)
"   :GvimColorTest   "(for GUI gvim)
function! VimColorTest(outfile, fgend, bgend)
  let result = []
  for fg in range(a:fgend)
    for bg in range(a:bgend)
      let kw = printf('%-7s', printf('c_%d_%d', fg, bg))
      let h = printf('hi %s ctermfg=%d ctermbg=%d', kw, fg, bg)
      let s = printf('syn keyword %s %s', kw, kw)
      call add(result, printf('%-32s | %s', h, s))
    endfor
  endfor
  call writefile(result, a:outfile)
  execute 'edit '.a:outfile
  source %
endfunction
" Increase numbers in next line to see more colors.
command! VimColorTest call VimColorTest('vim-color-test.tmp', 12, 16)

function! GvimColorTest(outfile)
  let result = []
  for red in range(0, 255, 16)
    for green in range(0, 255, 16)
      for blue in range(0, 255, 16)
        let kw = printf('%-13s', printf('c_%d_%d_%d', red, green, blue))
        let fg = printf('#%02x%02x%02x', red, green, blue)
        let bg = '#fafafa'
        let h = printf('hi %s guifg=%s guibg=%s', kw, fg, bg)
        let s = printf('syn keyword %s %s', kw, kw)
        call add(result, printf('%s | %s', h, s))
      endfor
    endfor
  endfor
  call writefile(result, a:outfile)
  execute 'edit '.a:outfile
  source %
endfunction
command! GvimColorTest call GvimColorTest('gvim-color-test.tmp')
```

https://vim.fandom.com/wiki/View_all_colors_available_to_gvim
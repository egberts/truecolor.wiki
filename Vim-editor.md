There are four settings in Vimscript that needs to be added AND deleted:

Delete the following from your `/.vimrc`, et. al.

    set background=dark

Add the following to your `/.bashrc`:

```vimscript
" colorscheme should be responsible for the background setting variable
" If your favorite colorscheme could NOT mucks with background setting, 
" clear it here:
"     set background&

if &t_RB is v:null
  " We want to know if we are unable to work with terminal emulator having
  " support for transparent background.
  echom "Background is null"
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
let background='dark'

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
endif

set laststatus=2
set statusline=
set statusline+=%2*
set statusline+=%{StatuslineMode()}
set statusline+=%1*
set statusline+=\ 
set statusline+=<
set statusline+=<
set statusline+=\ 
set statusline+=%f
set statusline+=\ 
set statusline+=>
set statusline+=>
set statusline+=%=
set statusline+=%m
set statusline+=%h
set statusline+=%r
set statusline+=\ 
set statusline+=%3*
"set statusline+=%{b:gitbranch}
set statusline+=%1*
set statusline+=\ 
set statusline+=%4*
set statusline+=%F
set statusline+=:
set statusline+=:
set statusline+=%5*
set statusline+=%l
set statusline+=:
set statusline+=%c
set statusline+=/
set statusline+=%L
set statusline+=%1*
set statusline+=|
set statusline+=%y
hi User2 ctermbg=lightgreen ctermfg=black guibg=lightgreen guifg=black
hi User1 ctermbg=black ctermfg=white guibg=black guifg=white
hi User3 ctermbg=black ctermfg=lightblue guibg=black guifg=lightblue
hi User4 ctermbg=black ctermfg=lightgreen guibg=black guifg=lightgreen
hi User5 ctermbg=black ctermfg=magenta guibg=black guifg=magenta

function! StatuslineMode()
  let l:mode=mode()
  if l:mode==#"n"
    return "NORMAL"
  elseif l:mode==?"v"
    return "VISUAL"
  elseif l:mode==#"i"
    return "INSERT"
  elseif l:mode==#"R"
    return "REPLACE"
  elseif l:mode==?"s"
    return "SELECT"
  elseif l:mode==#"t"
    return "TERMINAL"
  elseif l:mode==#"c"
    return "COMMAND"
  elseif l:mode==#"!"
    return "SHELL"
  endif
endfunction

function! StatuslineGitBranch()
  let b:gitbranch=""
  if &modifiable
    try
      let l:dir=expand('%:p:h')
      let l:gitrevparse = system("git -C ".l:dir." rev-parse --abbrev-ref HEAD")
      if !v:shell_error
        let b:gitbranch="(".substitute(l:gitrevparse, '\n', '', 'g').") "
      endif
    catch
    endtry
  endif
endfunction

augroup GetGitBranch
  autocmd!
  autocmd VimEnter,WinEnter,BufEnter * call StatuslineGitBranch()
augroup END

" utility function and mapping to assist with generating syntax assertions

function! SyntaxItem()
  return synIDattr(synID(line('.'),col('.'),1),'name')
endfunction

function! GetSyn()
  let matchgroup=SyntaxItem()
  let row=getcurpos()[1]
  let col=getcurpos()[2]
  echom printf("  AssertEqual SyntaxAt(%d,%d), '%s'", row, col, matchgroup)
endfunction


" vim: fdm=marker ts=2 sts=2 sw=2 fdl=0 et:
```
---
title: Kakoune Chronicles III
subtitle: Jump Mode
date: 2026-11-28
code: true
---

If I don't need a mouse, I don't want it. I love my keyboard, my keyboard driven editor, my keyboard shortcuts, my keyboard layout, the efficiency, the speed. But, I will concede, there are moments when the mouse wins. For example, the selection and navigation of arbitrary portions of text: you simply click wherever you want to go, or you drag your mouse and the selection follows.

The [Helix][helix] feature I missed the most when I first tried [Kakoune][kak] was `goto_word`. Just hit `gw`, and the buffer lights up with countless two-character labels. When you type a label, the cursor warps to the word underneath. It turns out, in this case, we don't need the mouse after all.

![Jump Mode Screenshot](jump-mode-test.png "Jump Mode in Action")

I'm writing this to explore [Mathieu Ablasou][author]'s [Jump Mode][src], my favorite implementation of this feature for my favorite piece of software. It relies only on built-in features, and is a clever and well-made demonstration of how Kakoune can be extended.

In effect, this plugin allows you to navigate faster than with a mouse and with near as much precision. There is no more need to take your hands off the keyboard. I find this particularly convenient in contexts where structural navigation is unhelpful, particularly prose (more on editing prose in "[Kakoune Chronicles II](/thoughts/kakoune-chronicles-2)").

If it wasn't exciting enough, this feature, enhanced by Kakoune's marks system, allows for the convenient creation of disjoint selections of words in the buffer, far beyond the capabilities of click and drag, and especially powerful in a multi-cursor, selection-centric editing model.

I will first give a short overview of marks in Kakoune to motivate the mechanism that underlies the plugin. I will then walk through much of Ablasou's code as an exercise. I will end with a practical description of the plugin's various modes and a short consideration of key mappings.

## Marks

Marks in Kakoune seem, at first, no more than complicated bookmarks. Indeed, `Z` saves your selections to a register and `z` restores them, even across buffers. 

Though a wonderful feature on its own, a mark in a register may be restored and combined with a selection in the buffer, and a selection in the buffer may be merged into a register. The corresponding keys are `<a-z>` and `<a-Z>`, respectively, though either action can be automated with scripts. 

In either case, we are given the choice to append the selections with `a`, keep their union with `u`, or keep their intersection with `i`. Appending is straightforward, but the union and intersection are less intuitive. Both require that the buffer and register possess an equal number of selections. They take, by pairs, the region enclosed by either the outermost points for a union, or the innermost points for an intersection.

```cpp
// from Kakoune src/normal.cc

// union
sel.set(std::min(sel.min(), other.min()),
        std::max(sel.max(), other.max()));

// intersection
sel.set(std::max(sel.min(), other.min()),
        std::min(sel.max(), other.max()));
```

A common use of marks is to create multiple cursors manually across a buffer. `C` and `s` are powerful and convenient, but often restrictive. With marks, on the other hand, we can forage across the buffer, picking up selections as we go. However, it is usually too inconvenient to repeat `<a-Z>a` every time we want to add a selection to a mark.

As an example, suppose we are renaming a complicated expression by selecting all of its occurrences in a region with `s`, perhaps followed by some other commands applied to the new selections. A typo in a variable could cause the regex to miss. Instead of starting over, fixing the typo, and trying to remember a complicated series of keys, we save our work with `Z`, select the mistake manually, and append the mark to our selection with `<a-z>`.

## Exploring Jump Mode

It is essential to understand marks because Jump Mode works by creating a mark on a selected word. The various commands it provides are built by creatively restoring that mark. Depending on which combination mode you use, including none at all, you can either jump to a word to easily navigate text without a mouse, append the new mark to avoid navigating manually and straining on `<a-Z>`, or extend to any word in the buffer just as fast as click-and-drag. 

The goal is to select every word in the viewport and create a map which associates the description of each selection to its label. Then, prompting for one, the corresponding selection is restored as desired. It is not a novel concept, but the quirks of Kakoune's configuration language make for something interesting to study.

In walking through the plugin, I will focus on the creation of the mark. I will not describe in depth how user input and faces are handled. I will be including example code from a version I have slightly modified. Please see the [original plugin][src] and [my version][src_modified] for reference. Since I am writing this mainly as a learning opportunity, I probably got a lot of things wrong. I welcome any corrections. 

### Select Words in Viewport

The first step in marking a particular word is to create the candidates. This is achieved with a few keys and a bit of regex. Doing so in a draft context is necessary so our existing selections are not overwritten. 

```kak
evaluate-commands -draft %{
  execute-keys 'gtGbx'
  execute-keys 's\w+<ret><a-i>w'
  execute-keys '<a-k>\A.{2,}\z<ret>)'
  evaluate-commands -client %val{client} -verbatim create_jump_state %val{selections_desc}
}
```

We select the viewport by going to the top of the screen, selecting to the bottom, and extending the selection to the bounds of the line. In Kakoune, this translates to `gtGbx`. We then create individual selections on each word. The first pass uses the regex `s\w+<ret>`, but is refined by selecting inside words with `<a-i>w`. To remove single characters and digits, keep only selections that are two characters or more, that is, matching `\A.{2,}\z`. 

A list containing the description of each of our selections can be retrieved from the expansion `%val{selections_desc}`. Each item in the list is, as documented,

> the range of the main selection, represented as `a.b,c.d` where `a` is the anchor line, `b` is the number of bytes from the start of the line to the anchor, `c` is the cursor line, `d` is the number of bytes from the start of the line to the cursor.

### Create a Map of Selections

The selection descriptions are passed to a new command, `create_jump_state`, which builds the map and saves the ranges for highlighting.

```kak
define-command -hidden create_jump_state -params .. %{
  evaluate-commands -save-regs '"ab' %{
    set-register a %arg{@}
    set-register b %opt{jump_labels}

    evaluate-commands -draft %{
      edit -scratch
      execute-keys '"a<a-P>a<space><c-r>b<esc>'
# . . .
```

The selection descriptions are saved to register `a`, and we set register `b` to a list of all possible jump labels---`aa` to `zz` by default. We open a scratch buffer in a draft context, paste all selections from register `a` with `"a<a-P>`, then append a space and the contents of register `b` to each selection. Since each register is a `str-list`, the selection descriptions and the labels zipper together.

As an example, from a buffer containing only the text `jump mode test`, a scratch buffer is generated containing the following text (selections annotated with the cursor on `]`).

```
1.1,1.4 aa1.6,1.9 ab1.11,1.14 ac
(        ](        ](          ]
```

Crucially, each range descriptor and label is a separate selection, over which we can iteratively apply commands. We can extract the valuable information from the original selection descriptions with capture groups, and use these expansions to create our map and ranges for highlighting.

```kak
# . . .
      evaluate-commands -itersel %{
        execute-keys 's\A(\d+)\.(\d+),(\d+)\.(\d+) (.{2})\z<ret>'
        set-register dquote %exp{
          set-option -add window jump_ranges "%reg{1}.%reg{2}+2|{JumpLabel}%reg{5}"
          set-option -add window jump_label_selection_map "%reg{5}=%reg{1}.%reg{2},%reg{3}.%reg{4}"
        }
        execute-keys 'R'
      }
      execute-keys -save-regs '' '%y'
      delete-buffer
    }
    set-option window jump_ranges %val{timestamp}
    set-option window jump_label_selection_map
    evaluate-commands %reg{dquote}
  }
}
```

This section of code demonstrates a few quirks of Kakoune script. Since we are in a draft context and have left the original buffer, we aren't allowed to set any options in the window scope. In fact, there is fundamentally no window as soon as the buffer is changed. Furthermore, buffer scope is also complicated by the fact that we're working in a scratch buffer.^1^ In this case, we want window scope, since Jump Mode and its state are only meaningful in the window that initiated it, but we also need the capture groups that depend on the disposable current selection. As a workaround, a recursive expansion is used to replace each selection with the command that appends the relevant options, exactly as if it were to be executed normally in the window.^2^ Effectively, we've created a script in the scratch buffer, which, after yanking, can be executed back in the regular client. Notice that we pass `-save-regs ''` so that the yank register is not rewritten. This technique is used multiple times throughout the code.

{{< aside >}}^1^ The selection map shouldn't be buffer local anyway. If you have two views into the same buffer trying to use Jump Mode at the same time, they shouldn't share state.{{< /aside >}}

{{< aside >}}^2^ The same expansion mechanism that allows us to expand the capture groups before setting the register could also be used to expand the selection context before evaluating the `set-option` commands in the main context. I have experimented with this idea, and it works properly and seems cleaner. I wonder if there was a reason Mathieu Ablasou avoided this? Perhaps there is a significant cost to switching context for every selection rather than once at the end? It did not seem noticeably slower in practice.{{< /aside >}}

### Retrieve a Selection from the Map

It remains to prompt the user for input and retrieve the selection from the map. Only, there is no built-in method to retrieve a value from a map in Kakoune. The final trick of Jump Mode is to put our map in a buffer and use `s` with regex to filter down.

```kak
evaluate-commands -save-regs '"' %{
  set-register dquote %opt{jump_label_selection_map}
  edit -scratch "jump_map@%val{client}"
  execute-keys '<a-P>'
  set-option buffer jump_selections %val{selections_desc}
  execute-keys 'ga'
}
```

Returning to the same `jump mode test`, the scratch buffer is as follows.

```
aa=1.1,1.4ab=1.6,1.9ac=1.11,1.14
(        ](        ](          ]
```

Just as when we pasted the ranges in our first scratch buffer, each selection is back-to-back following `<a-P>`. Filtering through individual selections is easy, but we need to retain the state when switching back to the main buffer. Hence, it is important that we save the selections. Otherwise, we would need to first put each selection on a new line so they can be found with `%<a-s>` later.

The final step is to prompt for input and restore the selection from the map. At each key change, the following command runs in a draft context and fails on `s` unless a valid label is provided.

```kak
define-command -hidden handle_jump_input -params 2 %{
  evaluate-commands -save-regs '^/' -draft -verbatim try %{
    edit -scratch "jump_map@%val{client}"
    select %opt{jump_selections}

    set-register / "\A\Q%arg{1}\E=(\d+\.\d+,\d+\.\d+)\z"
    execute-keys 's<ret>'
    evaluate-commands -draft -client %val{client} %exp{
      select %reg{1}
      execute-keys -save-regs '' 'Z'
    }
    evaluate-commands -client %val{client} %arg{2}
  }
}
```

Upon opening the map buffer and restoring the selections, we are able to look up the range of the requested label (`%arg{1}`) with `s` and some regex magic. `\Q` and `\E` are used as literal delimiters, since the input should not be parsed as regex. The capture group is the entire range descriptor, accessible later as `%reg{1}`.

To finally restore the selection, we need to get back to the original window. Draft context is still crucial, since we need to be careful with our original selections. This is achieved with the flags `-draft -client %val{client}`. The idea depends on the fact that the initial `eval -draft` inherits the client value that we want as an escape hatch. This is a typical Kakoune-ism for making meaningful changes to the main window state from within a draft context. In this case, we want to restore and save the jump selection description in the initial buffer, while maintaining the user's original selections. Hence, we mix both flags to step over into a different client while staying within a disposable context. If it wasn't already complicated enough, you also have to worry about the capture-group expansion that only exists in the draft context. This is solved with recursive expansions, described previously.

While in the draft copy of the main window, we set the default mark register to the selected range descriptor. This is what I previously called the jump mark. Note that the command takes an additional second argument and ends by evaluating it in the main client. This will be the final topic of the article, a key sequence to describe how we restore the jump mark.

## Putting It Together

At this point, we have a mark in the default register ready to go. Recalling the combination options for marks, the following three modes arise naturally. Each of the following snippets gives an option for that last argument.

### Replace

This is the mode I use primarily. It's ideal for quick navigation with a single cursor. Indicate a position, move to that position. Everything but the main selection is unchanged, provided your jump position doesn't collide with an existing selection. 

```kak
try %{
  execute-keys -save-regs 's' '<esc><a-,>"sZz"s<a-z>a<esc>'
} catch %{
  execute-keys '<esc>z<esc>'
}
```

- `<a-,>` : clear main selection
  - throws if only one selection---just restore with `z`
- `"sZ` : save remaining selections to register `s`
- `z` : restore selection from jump mark
- `"s<a-z>a` : append selections in register `s`

### Append

Append mode is identical to replace mode, except that we also save the main selection by omitting `<a-,>`. This is a command you might use to build a weird bunch of disconnected selections where regex or other built-in features are inconvenient. This replaces the unpleasant repetition of `<a-Z>a`.

It is worth noting that since we can only select entire words, appending manually still has its place for smaller selections.

```kak
execute-keys -save-regs 's' '<esc>"sZz"s<a-z>a<esc>'
```

### Extend

This is the complementary extending version of the regular replace mode. It allows you to select from your main selection to any ending word in view.

Since the union combination needs two equal-length selection lists, we only take the union of the main selection and the mark, leaving the remaining selections alone (absorbing those that existed within the created union).

```kak
execute-keys -save-regs 's' '<esc>"sZ,<a-z>u"s<a-z>a<esc>'
```

- `"sZ` : save all selections to register `s`
- `,` : collapse selections to main selection
- `<a-z>u` : union main selection with jump mark
- `"s<a-z>a` : append selections in register `s`

### Mapping Suggestions

I put these three commands under `goto` mode, though replace mode is useful enough to deserve its own key, `<tab>` perhaps. Note that the command names match my modified version.

```kak
map global goto w "<esc>:jump_mode_replace<ret>" -docstring "jump mode"
map global goto <a-w> "<esc>:jump_mode_append<ret>" -docstring "jump mode append"
map global goto W "<esc>:jump_mode_extend<ret>" -docstring "jump mode extend"
```

It seems slightly unnatural to put extend mode on `gW` rather than `Gw` in the built-in `goto (extend to)` mode. Unfortunately, it is not a separate mode that we can access for mapping, so `gW` is the simplest.^3^

{{< aside >}}^3^ `Gw` would need extra hooks on key-press of `g` or `G` to update an option that we can branch on. As an example, this is how `kak-lsp` is able to intercept all the various object selection modes, similarly inaccessible by `map`. This might be relevant in a future Kakoune Chronicle.{{< /aside >}}

## Conclusion

The honest truth of modal editing is `jkjkhhhhjjjkk`. Yes, there are better ways, but nobody is perfect. Sometimes I just want to move around text without feeling like it's a VimGolf puzzle.

In most cases, Kakoune's object mode makes navigation trivial anyway. Jump Mode fills the last gap for me, a way to move around at the word level of precision. Sometimes you just need to zap to a word and fix a typo or select a random chunk of a paragraph.

Jump Mode seems limited in that the only candidates are words. In reality, the concept is extremely flexible, as the initial candidates could effectively be replaced by anything we can select with Kakoune or regex, including lines, sentences, and paragraphs. This concept is well loved across editors, including in Emacs with [`avy`][avy], and in Vim with [`EasyMotion`][easymotion], both of which take the concept further in this direction. I like the scope of Jump Mode, but there is room for a plugin that continues the idea. 


[src]: <https://github.com/alexherbo2/dotfiles/blob/6ebc4017fb8cee757aaccbe23f44fa18f908e88c/.local/share/kak/autoload/jump_mode.kak>

[src_modified]: <https://github.com/ericsmoore/dotfiles/blob/8a8f088c4587a8574822a35987600fd777e00645/dot-config/kak/plugins/jump.kak>

[helix]: <https://helix-editor.com>

[avy]: <https://github.com/abo-abo/avy>

[easymotion]: <https://github.com/easymotion/vim-easymotion/tree/master>

[kak]: <https://kakoune.org>

[author]: <https://github.com/alexherbo2>

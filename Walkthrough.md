Based on be5invis's answer at [How should I use sfdhanautohint?](https://www.zhihu.com/question/37801263/answer/73640958).

This should be merged into README someday after I have sorted this out by a bit.

sfdhanautohint requires a lot of CPU, so be advised first.

Basically there are just three steps (already in readme):

```Bash
extract-features hans.sfd -o features.hgf   <PARAMETERS HERE>
hgfhint features.hgf -o hints.hgi           <PARAMETERS HERE>
applyhgi hints.hgi hans.sfd -o hans-out.sfd <PARAMETERS HERE AGAIN>
```

Preparation
-----------

The input sfd must (already in README):

1. include correct and complete TT point index info. You can obtain such an sfd by exporting to ttf and then convert ing back to sfd.
2. contain han characters (kanjis) only.
3. contain no TT hint instructions.

So for a normal TTF file, you might do this:

1. Run ttfautohint on it to generate hints for western/pan-latin text
2. Split out those non-han-char parts into another sfd. 
3. Delete all hints and save.

See repo readme for any scripts that helps you do this.

Parameter Adjustment
--------------------

Parameters determine how sfdhanautohint acts in various ways. Refer to README for more info.

What blue zones are: http://www.freetype.org/autohinting/blues.html

When using `paramadj`, you should turn off all browser scaling. While people often use `永東國酬愛鬱三力今靈書鷹袋` to see main design characteristics of a CJK typeface, you might need some different sets of characters or even some per-character checking.

Running sfdhanautohint in parallel
----------------------------------

`hgfhint` takes a lot of time, so we have a few extra parameters to help you out (someone should definitely move this to README):

* `-d` - blocks of work to divide into
* `-m` - which block of work to process

In the end just use `mergehgi -o OUTPUT INPUT_FILES...` to merge the generated files.

So for `n` processes, the thing looks like this in bash:

```Bash
for ((i=0; i<n; i++)); do
  hgfhint features.hgf -o hints_$i.hgi -d "$n" -m $i <PARAMETERS> &
done
eval "mergehgi -o hints.hgi hints{0..n-1}.hgi"
```

Using Makefiles with `-j` is recommended. GNU Parallel might work if you want to spread your task across machines.

More Makefile
-------------

If you are developing a font and want to use the dependency tracking features of Makefiles, you can try some per-glyph file layout provided by the SFDir layout. In this way, you will be able to do some glyph-level increment hint generation.

The makefile should end up saying:

- The big hgi file depends on hgis for each `$(patsubst %.glyph,%.hgi,$(wildcard src/foo.sfdir/*.glyph))`, and making it is just merging the hgi files.
- The procedure for making an `.hgi` from a `.glyph` looks like:
  
  ```Bash
  # merge props with glyph to produce a minimal sfd
  # change BeginChars to match your encoding
  ( sed '$d' font.props; echo 'BeginChars: 65540 1'; echo; cat NAME.glyph; echo EndChars; echo EndSplineFont ) | \
    ~/node_modules/sfdhanautohint/fontforge-scripts/extract-han.pe /dev/stdin /dev/stdout | \
    hgfhint -o NAME.hgi /dev/stdin
  ```
  - Non-han characters as well as hint info will (hopefully) be filtered out by `extract-han.pe`.
  - Will anyone actually write the makefiles?

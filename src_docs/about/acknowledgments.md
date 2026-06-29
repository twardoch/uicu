# Acknowledgments

## ICU — International Components for Unicode

[ICU](https://icu.unicode.org/) is developed and maintained by IBM and the Unicode Consortium. It is the reference implementation of Unicode and I18N support, used inside Chrome, Android, macOS, and many other major platforms.

## PyICU

[PyICU](https://gitlab.pyicu.org/main/pyicu) provides Python bindings for ICU via a C extension. UICU sits on top of PyICU and would not be possible without it.

## fontTools

[fontTools](https://github.com/fonttools/fonttools) is a font engineering toolkit that also ships rich Unicode metadata (scripts, blocks, OpenType ranges). UICU uses `fontTools.unicodedata` to supplement ICU's character data.

## Contributors

See [GitHub contributors](https://github.com/twardoch/uicu/graphs/contributors).

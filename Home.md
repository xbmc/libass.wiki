This is a special build of libass for Windows that integrates some specific optimizations.

Main changes:

- Add cmake integration
- Implement support to read fonts from a custom directory by using DirectWrite as a font provider; this replaces the default internal font loader in `ass_set_fonts_dir`
- Add support for Unicode filenames

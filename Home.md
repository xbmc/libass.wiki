This is a special libass for Window builds that integrate some optimizations

Main changes:
- Add cmake integration
- Implemented support to read fonts from a custom directory by using DirectWrite font provider, to replace the currently faulty default font loader in `ass_set_fonts_dir`
- Add support to handle unicode filenames

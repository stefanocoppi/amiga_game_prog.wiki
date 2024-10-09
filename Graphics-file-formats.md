In the Amiga days, the most popular graphics format was IFF, used by the famous graphics software Deluxe Paint.

Today it is more convenient to use a Windows software to create graphics, such as [Pro Motion NG](https://www.cosmigo.com/). As a graphic format we will use PNG.

The most convenient format to use when programming in Assembly is the RAW format, which is a sequence of bytes that directly represents the graphic data, without any metadata or header.

The VASM assembler provides a directive to include a RAW file in the source code.

The directive has the following syntax:

`incbin <raw_filename>`




https://github.com/tditlu/amigeconv
![](v)# Welcome to the unix-and-shell-programming-16CS33 wiki!
user command:gzip 
options:S, t, v, V, #
description:
NAME
       gzip - compress or expand files

SYNOPSIS
       gzip [ -acdfhlLnNrtvV19 ] [-S suffix] [ name ...  ]
      

DESCRIPTION
       Gzip  reduces  the  size  of  the  named  files using Lempel-Ziv coding
       (LZ77).  Whenever possible, each file  is  replaced  by  one  with  the
       extension .gz, while keeping the same ownership modes, access and modi‐
       fication times.  (The default extension is -gz for VMS,  z  for  MSDOS,
       OS/2  FAT, Windows NT FAT and Atari.)  If no files are specified, or if
       a file name is "-", the standard input is compressed  to  the  standard
       output.  Gzip will only attempt to compress regular files.  In particu‐
       lar, it will ignore symbolic links.

       If the compressed file name is too long for its file system, gzip trun‐
       cates  it.   Gzip  attempts to truncate only the parts of the file name
       longer than 3 characters.  (A part is delimited by dots.) If  the  name
       consists  of  small  parts  only,  the longest parts are truncated. For
       example, if file names are limited to 14 characters, gzip.msdos.exe  is
       compressed to gzi.msd.exe.gz.  Names are not truncated on systems which
       do not have a limit on file name length.

       By default, gzip keeps the original file name and timestamp in the com‐
       pressed  file.  These  are used when decompressing the file with the -N
       option. This is useful when the compressed file name was  truncated  or
       when the time stamp was not preserved after a file transfer.

             Files created by zip can be uncompressed by gzip only if  they  have  a
       single  member  compressed with the 'deflation' method. This feature is
       only intended to help conversion of tar.zip files to the tar.gz format.
       To  extract  a zip file with a single member, use a command like gunzip
       , Inter‐
       net RFC 1952 (May 1996).  The zip deflation format is specified  in  P.
       Deutsch,  DEFLATE  Compressed  Data  Format  Specification version 1.3,
       , Internet RFC 1951 (May 1996).


OPTIONS:

       --
       -S .suf --suffix .suf
              Use suffix .suf instead of .gz. Any suffix  can  be  given,  but
              suffixes other than .z and .gz should be avoided to avoid confu‐
              sion when files are transferred to other systems.  A null suffix
              forces  gunzip  to  try decompression on all given files regard‐
              less of suffix, as in:

                  gunzip -S "" *       (*.* for MSDOS)

              Previous versions of gzip used the .z suffix. This  was  changed
              to avoid a conflict with pack(1).https://github.com/manuja1999/unix-and-shell-programming-16CS33/commit/30d1413a22d29b1ac8815c52e6daf9b0b6a85a25


-t test
              Test. Check the compressed file integrity.
https://github.com/manuja1999/unix-and-shell-programming-16CS33/commit/7dc949d362c2112ad611f0636ebe687416d72d54

        -v --verbose
              Verbose. Display the name and percentage reduction for each file
              compressed or decompressed.https://github.com/manuja1999/unix-and-shell-programming-16CS33/commit/30d1413a22d29b1ac8815c52e6daf9b0b6a85a25

       -V --version
              Version. Display the version number and compilation options then
              quit.https://github.com/manuja1999/unix-and-shell-programming-16CS33/commit/7dc949d362c2112ad611f0636ebe687416d72d54

       -# --fast --best
              Regulate  the  speed of compression using the specified digit #,
              where -1 or --fast  indicates  the  fastest  compression  method
              (less  compression)  and -9 or --best indicates the slowest com‐
              pression method (best  compression).   The  default  compression
              level is -6 (that is, biased towards high compression at expense
              of speed).https://github.com/manuja1999/unix-and-shell-programming-16CS33/commit/30d1413a22d29b1ac8815c52e6daf9b0b6a85a25



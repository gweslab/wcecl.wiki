# Converting Executables
In order to run Windows CE executables in Win32 environment ([detailed here](https://github.com/feel-the-dz3n/wcecl/wiki/How-it's-working)) you have to convert executable and related libraries by changing subsystem number to ``Win32 GUI``

# Tools may help you

## setsubsys
 - Compiles with PBCC 6, uses Win32 API
 - [Source code & compiled](https://mega.nz/#F!a0MimALI!4qb_JIv-bq_F3nkx1pWb9g) (mega.nz)
 - Usage:
   - setsubsys.exe [portable executable path]
   - converts any subsystem to Win32
   - and Win32 GUI to Win32 CUI
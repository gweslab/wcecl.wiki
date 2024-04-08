WCECL supports Windows CE's Solitare executable imports and code executes just **almost** fine. 

# Compiled executables
You can **download** compiled executables here: [CE 6 Games.zip](https://github.com/dz333n/wcecl/files/14910224/CE.6.Games.zip).
Archive contains 
 - compiled x86 versions of
   - solitare.exe (from Windows CE 6.0)
   - pegcards.dll (from Windows CE 6.0)
   - freecell.exe (from Windows CE 6.0)
 - pdb files for the executables

# Detailed
1. Copy x86 versions of ``solitare.exe`` & ``pegcards.dll`` to the destination folder.
2. Change subsystem of these PEs to Win32 GUI ([how?](https://github.com/feel-the-dz3n/wcecl/wiki/Converting-Executables))
3. Put the latest compiled WCECL libraries (``coredll.dll``) in the destination folder.
4. Run ``solitare.exe`` as a usual application (you can use a debugger if needed)
   
![image](https://user-images.githubusercontent.com/25367511/62229308-12b20b00-b3c8-11e9-8963-bf59edb04300.png)

# [Problem Discussion](https://github.com/feel-the-dz3n/wcecl/issues/6)

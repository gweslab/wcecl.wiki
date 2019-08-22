WCECL supports Windows CE's Solitare executable imports and code executes just **almost** fine. At the moment it fails for unknown reason, but with debugger you can see that a lot of functions are working.

# Compiled executables
You can **download** compiled executables [here](https://mega.nz/#F!jhUglCbR!1JezEQ1nXvWC-qj_cAJyGA) (mega.nz).
Archive contains 
 - compiled x86 versions of
   - solitare.exe (from Windows CE 6.0)
   - pegcards.dll (from Windows CE 6.0)
   - coredll.dll (WCECL) (**outdated**)
 - pdb files related to executables (**outdated**)

If ``coredll`` is outdated, you can replace it with a new version.

# Detailed
1. Copy x86 versions of ``solitare.exe`` & ``pegcards.dll`` to the destination folder.
2. Change subsystem of these PEs to Win32 GUI ([how?](https://github.com/feel-the-dz3n/wcecl/wiki/Converting-Executables))
3. Put the latest compiled WCECL libraries (``coredll.dll``) in the destination folder.
4. Run ``solitare.exe`` as usual application (you can use debugger)
   
   **There's a problem that causes program's main window not to be shown, so you may force show it using software like Process Hacker or Winspy**

   ![image](https://user-images.githubusercontent.com/25367511/62229308-12b20b00-b3c8-11e9-8963-bf59edb04300.png)

# [Problem Discussion](https://github.com/feel-the-dz3n/wcecl/issues/6)

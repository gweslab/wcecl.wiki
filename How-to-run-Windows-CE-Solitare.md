WCECL supports Windows CE's Solitare executable imports and code executes just **almost** fine. At the moment it fails for unknown reason, but with debugger you can see that a lot of functions are working.

# Compiled executables
You can **download** compiled executables [here](https://mega.nz/#F!jhUglCbR!1JezEQ1nXvWC-qj_cAJyGA) (mega.nz).
Archive contains 
 - compiled x86 versions of
   - solitare.exe (from Windows CE 6.0)
   - pegcards.dll (from Windows CE 6.0)
   - coredll.dll (WCECL) (may be outdated)
 - pdb files related to executables

If ``coredll`` is outdated, you can replace it with a new version.

# Detailed
1. Copy x86 versions of ``solitare.exe`` & ``pegcards.dll`` to the destination folder.
2. Change subsystem of these PEs to Win32 GUI ([how?](https://github.com/feel-the-dz3n/wcecl/wiki/Converting-Executables))
3. Put the latest compiled WCECL libraries (``coredll.dll``) in the destination folder.
4. Run ``solitare.exe`` as usual application (you can use debugger)
   - At the moment solitare fails with message below:

   ![image](https://user-images.githubusercontent.com/25367511/60118881-e5998980-9785-11e9-8ced-db180b093e71.png)

# Problem Details
Fails at the first call to ``InvalidateRect``. After [``bd0ee10``](https://github.com/feel-the-dz3n/wcecl/commit/bd0ee10a5e2013f51ede2d0d627b90e3aee5a842) fails after the first call to ``LoadCursorW``.
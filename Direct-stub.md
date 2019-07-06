# Meaning
Direct stub is defined in module exports file ([wcecl/coredll/exports.def](https://github.com/feel-the-dz3n/wcecl/blob/master/COREDLL/Exports.def)) and creates a full copy of Win32 function

# Example
``CreateWindowEx @1`` will create a function in COREDLL exports, which will have the same properties as Win32 CreateWindowEx, but will have ordinal 1.

# [Debugging in Visual Studio](https://github.com/feel-the-dz3n/wcecl/wiki/Debug-&-breakpoints-with-Visual-Studio-2017)
You can't debug such function in Visual Studio, so it's better to convert it in a [normal stub](https://github.com/feel-the-dz3n/wcecl/wiki/Normal-stub).
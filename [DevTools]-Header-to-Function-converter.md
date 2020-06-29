## What is this?

[![image](https://user-images.githubusercontent.com/25367511/62890021-3de31580-bd4b-11e9-8c9c-e37253196111.png)](https://user-images.githubusercontent.com/25367511/62890021-3de31580-bd4b-11e9-8c9c-e37253196111.png)

This program converts header to a working function (normal stub).

## Usage

 - Start ``HeaderToFunction.exe``
   - Requires .NET Framework 4.0
 - Insert any function definition to the source box:
```cpp
HWND
WINAPI
CreateWindowExW(
    DWORD dwExStyle,
    LPCWSTR lpClassName,
    LPCWSTR lpWindowName,
    DWORD dwStyle,
    int X,
    int Y,
    int nWidth,
    int nHeight,
    HWND hWndParent ,
    HMENU hMenu,
    HINSTANCE hInstance,
    LPVOID lpParam);
```
 - Configure program and hit **convert** to get a result:
```cpp
HWND WINAPI CreateWindowExW_WCECL(
	DWORD dwExStyle,
	LPCWSTR lpClassName,
	LPCWSTR lpWindowName,
	DWORD dwStyle,
	int X,
	int Y,
	int nWidth,
	int nHeight,
	HWND hWndParent,
	HMENU hMenu,
	HINSTANCE hInstance,
	LPVOID lpParam)
{
	auto result = CreateWindowExW(
		dwExStyle,
		lpClassName,
		lpWindowName,
		dwStyle,
		X,
		Y,
		nWidth,
		nHeight,
		hWndParent,
		hMenu,
		hInstance,
		lpParam);
	return result;
}
```

 - Use your brand new code in WCECL.
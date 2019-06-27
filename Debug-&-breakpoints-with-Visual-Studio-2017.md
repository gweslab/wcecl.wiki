 - Download repository and **open WinCeCompatLayer solution**

   [![image](https://user-images.githubusercontent.com/25367511/60290384-588b3780-9921-11e9-8989-8742a82b990b.png)](https://user-images.githubusercontent.com/25367511/60290384-588b3780-9921-11e9-8989-8742a82b990b.png)

 - Start program you want to debug, but **do not** close window like below

   [![image](https://user-images.githubusercontent.com/25367511/60290262-0f3ae800-9921-11e9-9d8c-b86ad19d0fd3.png)](https://user-images.githubusercontent.com/25367511/60290262-0f3ae800-9921-11e9-9d8c-b86ad19d0fd3.png)

 - Open **Task Manager**, **select program** that you want to debug, open **context menu** and click **Debug**

   [![image](https://user-images.githubusercontent.com/25367511/60290469-85d7e580-9921-11e9-9be9-102959b013e4.png)](https://user-images.githubusercontent.com/25367511/60290469-85d7e580-9921-11e9-9be9-102959b013e4.png)

 - In opened window **choose opened solution** and **click OK**
   
   [![image](https://user-images.githubusercontent.com/25367511/60290587-b750b100-9921-11e9-862c-46070ff06616.png)](https://user-images.githubusercontent.com/25367511/60290587-b750b100-9921-11e9-862c-46070ff06616.png)

 - Now you can configure your **breakpoints** if you want
  
   [![image](https://user-images.githubusercontent.com/25367511/60290656-dfd8ab00-9921-11e9-8321-8e2f044293e5.png)](https://user-images.githubusercontent.com/25367511/60290656-dfd8ab00-9921-11e9-8321-8e2f044293e5.png)

 - Return to the window from the 1st step and **click OK** to continue

 - After breaking a program, you can view anything as in usual VC++ Debug session! You can view arguments

   [![image](https://user-images.githubusercontent.com/25367511/60290748-16aec100-9922-11e9-895c-c2dae639e06a.png)](https://user-images.githubusercontent.com/25367511/60290748-16aec100-9922-11e9-895c-c2dae639e06a.png)

 - Or you can view returnable values. That's why code looks like below: we want to save returned value for debugging.

   [![image](https://user-images.githubusercontent.com/25367511/60290898-69887880-9922-11e9-94f6-0dcab6d5b9b6.png)](https://user-images.githubusercontent.com/25367511/60290898-69887880-9922-11e9-94f6-0dcab6d5b9b6.png)

 - Additionally you can handle Win32 errors like here
```cpp
if (w32err(result == NULL))
{
    auto win32error = GetLastError();
    DebugBreak();
}
```
``w32err`` checks for expression and works only if debugger is present. Here how it works:

[![image](https://user-images.githubusercontent.com/25367511/60291250-3abed200-9923-11e9-9ba4-bfadc7f48b88.png)](https://user-images.githubusercontent.com/25367511/60291250-3abed200-9923-11e9-9ba4-bfadc7f48b88.png)

 - Additionally, you can change code when program is paused!

   [![image](https://user-images.githubusercontent.com/25367511/60291068-d00d9680-9922-11e9-8033-aa5c93262a7e.png)](https://user-images.githubusercontent.com/25367511/60291068-d00d9680-9922-11e9-8033-aa5c93262a7e.png)
# Files
| File type     | Extension  |-| File type     | Extension  |
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| C++ Source code | (name).cpp |-| HLSL Pixed shader| (name).ps.hlsl |
| C++ Header file | (name).h   |-| HLSL Vertex shader| (name).vs.hlsl |
| C Source code   | (name).c   |-| HLSL Geometry shader| (name).gs.hlsl |
| C Header file   | (name).h   |-| Lua script code | (name).script |

# Copyright Notice
Every new file should have this line at the header of file
```
//////////////////////////////////////////////////////////
// Desc   : {Description of file}
// Author : {Your name here!}
//////////////////////////////////////////////////////////
// IX-Ray Project
```

# C++ Variables Expansion
| Type | Small name |
| ------------- |:-------------:|
| usigned int | u32 |
| usigned long long| u64 |
| const char[32]| string32|
| const char[64]| string64|
| const char[128]| string128|
| const wchar_t[32]| wstring32|
| const wchar_t[64]| wstring64|
| const wchar_t[128]| wstring128|

# STD Container Expansion
| Type | Expansion 
| -------------| :-------------:|
| std::vector | xr_vector |
| std::unordered_map| xr_hash_map  |
| std::map| xr_map |
| std::string | xr_string |
| std::set| xr_set |

# STL Expansion
| Type | Expansion |-| Type | Expansion |
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| strlen | xr_strlen |-| strcpy | xr_strcpy |
| strext | xr_strext |-| strcat | xr_strcat |
| strcmp | xr_strcmp |-| sprintf | xr_sprintf|
| strcmpi| xr_strcmpi|-| | |

# Naming conventions
* PascalStyle naming
* Classes should have first capital letter 'C'.
* Enumerations should have first capital letter 'E'
* Interfaces should have first capital letter 'I'
* Global variables should have prefix 'g_'

# C++ Language restrictions
* Do not use C++ exceptions at all
* * Avoid using C style exception handling, unless it's discussed with engineering team
* Do not use multi inheritance, unless you deriving from interfaces
* Do not use `auto`, unless for iterators and lambdas
* * Still, it's recommended (but not mandatory) to specify full type everywhere
* * For maps it's recommended to use a new for-range format
* * Use auto iterator
```cpp 
for(auto It = alife_object.begin(); It != alife_object.end(); It++)
{
      CObject* = *it;
      ...
}
```
* Do not use old include guards 
* * Use `#pragma once`
* Declaring 'const' functions is mandatory if function does not change class variables
* * const variables is NOT mandatory
* Function should try accept parameters by link, rather then coping for types more then machine word (8 byte)
* Friend classes should be avoided if possible
* Overrided virtual functions must be specified with keyword `override`
```cpp
virutal void SomeFunc() override;
```
* Using `nullptr` is mandatory everywhere where it can be used
* Use strong typed enums, if possible
* Member initialization should be in header if can be expressed in one line. Multiple line initializations must be done in constructor
* `using namespace` is prohibited
* * But, the allocation of types from the namespace is allowed: 
```cpp 
using std::filesystem::path;
// -- Or 
using fs_path = std::filesystem::path;
```
## Memory allocation
* malloc, calloc (malloc) and realloc are forbidden to use. The use of `xr_alloc` is allowed.
* To allocate memory, the new operator is used, to free memory, `xr_delete` is used, which automatically leads the pointer to nullptr.

# Code Formatting
* Braces should be used everytime, **even for single line**
* * Example:
```cpp
// -- Only for return/break/continue
if (bThing)
    return;

if (bOneLine)
{
    MakeLine();
}

if (bHaveSomething)
{
    InsertYourGameHere();
}
else
{
    CallMarkRein();
}
```
* Ternary operator is allowed, but only one per line
* * Executing functions should be done without ternary operator
* Use tabs, instead multiple spaces
* For switch case use this example as rule:
```cpp
switch (condition)
{
    case 1:
        ...
        // falls through

    case 2:
        ...
        break;

    case 3:
        ...
        return;

    case 4:
    case 5:
        ...
        break;

    default:
        break;
}
```
* * If you use braces in one `case` statement - please add braces to all others `case` in that `switch`

# Casts
* C style casts allowed and more preferred then `static_cast`
* Use `smart_cast` instead `dynamic_cast` if `smart_cast` available

# Third Party code
* Modifying third party code is allowed

## General
* Includes should be at the top of the file, except for luabind.
* Global and static variable declarations also should be on top, after includes

# Range Base For
## numeric 
* Bad
```cpp 
for(auto It: vector_int)
```
* Good
```cpp 
for(int It: vector_int)
```
## map
* Bad
```cpp 
for(auto It: map_int_strng)
```
* Good
```cpp 
for(auto &[id, name]: vector_int)
```

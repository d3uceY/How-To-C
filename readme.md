If you're starting C on Windows in 2026, I recommend one of these two setups:

### Option 1: MSYS2 + GCC (Best for learning C and cross-platform development)

This is what many C developers use today because it gives you GCC, Make, GDB, and Unix-style tools. The official mingw-w64 project recommends MSYS2 as the easiest way to get GCC on Windows. ([MinGW-w64][1])

#### Step 1: Install MSYS2

Go to:

[MSYS2 Official Website](https://www.msys2.org/?utm_source=chatgpt.com)

Install with the default settings.

#### Step 2: Open the UCRT64 terminal

After installation, launch **"MSYS2 UCRT64"** from the Start Menu.

#### Step 3: Update packages

Run:

```bash
pacman -Syu
```

You may need to close and reopen the terminal and run it again. ([YouTube][2])

#### Step 4: Install GCC

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc
```

Official MSYS2/mingw-w64 documentation currently recommends this package. ([MinGW-w64][1])

#### Step 5: Verify

```bash
gcc --version
```

#### Step 6: Add GCC to PATH (optional but recommended)

Add:

```text
C:\msys64\ucrt64\bin
```

to your Windows PATH environment variable. ([YouTube][3])

#### Compile your first program

Create `hello.c`:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, World!\n");
    return 0;
}
```

Compile:

```bash
gcc hello.c -o hello.exe
```

Run:

```bash
hello.exe
```

---

### Option 2: Visual Studio Community + MSVC (Best for Windows development)

Install:

[Visual Studio Community](https://visualstudio.microsoft.com/vs/community/?utm_source=chatgpt.com)

During installation, select:

**Desktop development with C++**

This installs the Microsoft C/C++ compiler (MSVC), Windows SDK, debugger, and build tools. ([Microsoft Learn][4])

Compile from the Developer Command Prompt:

```cmd
cl hello.c
```

---

## What editor should you use?

As a web developer, I'd suggest:

| Editor                                                                      | Recommendation              |
| --------------------------------------------------------------------------- | --------------------------- |
| Visual Studio Code + MSYS2                                                  | Best lightweight setup      |
| [Visual Studio](https://visualstudio.microsoft.com/?utm_source=chatgpt.com) | Best all-in-one Windows IDE |
| [CLion](https://www.jetbrains.com/clion/?utm_source=chatgpt.com)            | Excellent but paid          |

For someone already comfortable with JavaScript, Go, and web development, **VS Code + MSYS2 + GCC** is usually the smoothest path.

### Useful VS Code extensions

* C/C++ (Microsoft)
* C/C++ Extension Pack
* Code Runner (optional)

### Learning roadmap

1. Variables and types (`int`, `char`, `float`)
2. Functions
3. Arrays
4. Pointers
5. Structs
6. Dynamic memory (`malloc`, `free`)
7. File I/O
8. Data structures
9. Build systems (Make/CMake)

Since you've worked with Go before, you'll pick up the syntax quickly. The biggest new concepts will be **manual memory management** and **pointers**. Those are worth spending extra time on because they're fundamental to C.

[1]: https://www.mingw-w64.org/getting-started/msys2/?utm_source=chatgpt.com "Windows / MSYS2 (GCC) - mingw-w64"
[2]: https://www.youtube.com/watch?v=Avib7KeXV1A&utm_source=chatgpt.com "How to Install C/C++ Programming Toolset ( gcc g++ gdb ) in Windows 11 using mingw-w64 and msys2 - YouTube"
[3]: https://www.youtube.com/watch?v=rwzNjlksHN4&utm_source=chatgpt.com "How to Install a C Compiler on Windows Using MSYS2 & GCC - YouTube"
[4]: https://learn.microsoft.com/en-gb/cpp/build/vscpp-step-0-installation?view=msvc-170&utm_source=chatgpt.com "Install C and C++ support in Visual Studio | Microsoft Learn"

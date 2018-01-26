# Lesson 2 : Create and show a basic window

Before we initilize and darw something, we have to create a Win32 window. We will use window.h header to new memory and create our first window.

- [Lesson 2 : Create and show a basic window](#lesson-2-create-and-show-a-basic-window)
    - [Create a header for other headers](#create-a-header-for-other-headers)
    - [Create a process entry function](#create-a-process-entry-function)
    - [Register window class](#register-window-class)
    - [Show the window](#show-the-window)
    - [Main loop](#main-loop)
    - [Result](#result)
    - [Full Code](#full-code)

## Create a header for other headers

In order to manage other headers which are used in our project, we create a header named **stdafx.h**. And there is the content in below.

``` cpp
// stdafx.h
#pragma once

#ifndef WIN32_LEAN_AND_MEAN
#define WIN32_LEAN_AND_MEAN
#endif

#include <windows.h>

#include <d3d12.h>
#include <dxgi1_4.h>
#include <D3Dcompiler.h>
#include <DirectXMath.h>
#include "d3dx12.h"

#include <string>
#include <wrl.h>
#include <shellapi.h>
```

## Create a process entry function

Back to the **main.cpp**,  we prepare to create a entry function for our process likes below.

```cpp
#include "stdafx.h"

_Use_decl_annotations_
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE, LPSTR, int nCmdShow)
{
    return 0;
}
```

The code above is a basic function for entry. Now we will initialize the window class contains information the window needs.

```cpp
// Initialize the windows class.

WNDCLASSEX windowClass = { 0 };
windowClass.cbSize = sizeof(WNDCLASSEX);
windowClass.style = CS_HREDRAW | CS_VREDRAW;
windowClass.lpfnWndProc = WindowProc;
windowClass.hInstance = hInstance;
windowClass.hCursor = LoadCursor(NULL, IDC_ARROW);
windowClass.lpszClassName = L"D3D12Basic";
RegisterClassEx(&windowClass);

RECT windowRect = {0, 0, 800, 600};
AdjustWindowRect(&windowRect, WS_OVERLAPPEDWINDOW, FALSE);
```

You would find there is a varibale, **WindowProc**, it shows as not defined. It is a Callback procedure we have to implement.  So we will define this function ahead of WinMain and implement it after it. Or you can just put the implementation before WinMain.

```cpp
LRESULT CALLBACK WindowProc(HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam)
{
    switch (message)
    {
        case WM_DESTROY:
            PostQuitMessage(0);
            return 0;
    }

    return DefWindowProc(hWnd, message, wParam, lParam);
}
```

## Register window class

Now, we have already any information about window, we just need to register the window.  You can also call this step as "Create window". The code likes below.

```cpp
// Create the window and store a handle to it.
HWND hwnd = CreateWindow(
    windowClass.lpszClassName,
    L"D3D12Basic",
    WS_OVERLAPPEDWINDOW,
    CW_USEDEFAULT,
    CW_USEDEFAULT,
    800,
    600,
    nullptr,
    nullptr,
    hInstance,
    nullptr);
```

## Show the window

After creating the window, we just call **ShowWindow** API to show our window.

```cpp
ShowWindow(hwnd, nCmdShow);
```

## Main loop

Final, we have to reamin a while loop in order to call our d3d12 component later.

```cpp
// Main sample loop.
MSG msg = {};
while (msg.message != WM_QUIT)
{
    // Process any messages in the queue.
    if (PeekMessage(&msg, NULL, 0, 0, PM_REMOVE))
    {
        TranslateMessage(&msg);
        DispatchMessage(&msg);
    }
}
```

## Result

Now, you can press **F5** to see the result, it should like below.

[[images/lessons/L2-1.png]]

## Full Code

```cpp
#include "stdafx.h"

LRESULT CALLBACK WindowProc(HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam);

_Use_decl_annotations_
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE, LPSTR, int nCmdShow)
{
    // Initialize the windows class.
    WNDCLASSEX windowClass = { 0 };
    windowClass.cbSize = sizeof(WNDCLASSEX);
    windowClass.style = CS_HREDRAW | CS_VREDRAW;
    windowClass.lpfnWndProc = WindowProc;
    windowClass.hInstance = hInstance;
    windowClass.hCursor = LoadCursor(NULL, IDC_ARROW);
    windowClass.lpszClassName = L"D3D12Basic";
    RegisterClassEx(&windowClass);

    RECT windowRect = {0, 0, 800, 600};
    AdjustWindowRect(&windowRect, WS_OVERLAPPEDWINDOW, FALSE);

    // Create the window and store a handle to it.
    HWND hwnd = CreateWindow(
        windowClass.lpszClassName,
        L"D3D12Basic",
        WS_OVERLAPPEDWINDOW,
        CW_USEDEFAULT,
        CW_USEDEFAULT,
        800,
        600,
        nullptr,
        nullptr,
        hInstance,
        nullptr);

    ShowWindow(hwnd, nCmdShow);

    // Main sample loop.
    MSG msg = {};
    while (msg.message != WM_QUIT)
    {
        // Process any messages in the queue.
        if (PeekMessage(&msg, NULL, 0, 0, PM_REMOVE))
        {
            TranslateMessage(&msg);
            DispatchMessage(&msg);
        }
    }

    return 0;
}

// Main message handler for application.
LRESULT CALLBACK WindowProc(HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam)
{
    switch (message)
    {
        case WM_DESTROY:
            PostQuitMessage(0);
            return 0;
    }

    return DefWindowProc(hWnd, message, wParam, lParam);
}
```
# 🧱 Compiling the Tool

This guide outlines how to build the Recoil Compensation Tool from source using either **MSYS2 (MinGW)** or **Microsoft Visual Studio (MSVC)**.

---

## 📦 Recommended Build System: MSYS2 + MinGW

### ✅ Step 1: Install MSYS2

Download and install from:  
🔗 https://www.msys2.org/

Once installed, open **MSYS2 MinGW 64-bit** (not the UCRT or CLang variants).

### 📥 Step 2: Update and Install Dependencies

    pacman -Syu
    pacman -S base-devel gcc cmake ninja git

> These include the compiler, build tools, CMake, and Ninja.

### 🔧 Step 3: Clone the Repository

    git clone https://github.com/Harry-Hopkinson/R6-No-Recoil.git
    cd R6-No-Recoil

### 🛠️ Step 4: Configure and Build

    mkdir build
    cd build
    cmake .. -G Ninja -DCMAKE_BUILD_TYPE=Release
    ninja

This will create the final `.exe` inside the `build/` folder.

---

## 🧱 Alternative: Building with Microsoft Visual Studio (MSVC)

You can also build the tool with **Visual Studio 2022 or later** using the native Windows toolchain.

### ✅ Step 1: Install Visual Studio

Ensure the following workloads are installed:

- Desktop development with C++
- CMake tools for Windows

### 📥 Step 2: Clone the Repository

Open a `Developer Command Prompt for VS` or PowerShell:

    git clone https://github.com/Harry-Hopkinson/R6-No-Recoil.git
    cd R6-No-Recoil

### 🛠️ Step 3: Generate Build Files

    mkdir build
    cd build
    cmake .. -G "Visual Studio 17 2022" -A x64

### 🔨 Step 4: Build (Ninja version)

    cmake --build . --config Release

Or, with Visual Studio:

1. Open `R6-No-Recoil/CMakeLists.txt` in Visual Studio.
2. Select "Release" configuration.
3. Click "Build > Build All".

---

## 📁 Output

After building, the final `.exe` can be found in:

- MSYS2: `build/r6-no-recoil.exe`
- MSVC: `build/Release/r6-no-recoil.exe`

---

## 🧪 Running the Tool

To run after compiling:

    ./build/r6-no-recoil.exe

Or just double-click from File Explorer.

---

## 💡 Notes

- CMake 3.20+ recommended.
- Ninja is faster and preferred for all builds.
- MSYS2 is lightweight and easier for minimal environments.

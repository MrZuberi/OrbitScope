# OrbitScope

OrbitScope is a desktop application built using C++ and OpenGL for viewing live asteroids around all planets in our solar system. It opens on a view of the Sun and all eight planets with their orbit paths, then lets you switch into a focused asteroid mode that isolates a single planet and shows real, live asteroids currently approaching it, using data from NASA and JPL

<p align="center">
  <img src="images/image1.png" alt="OrbitScope solar system view" width="800" />
</p>

<p align="center">
  <img src="images/image2.png" alt="OrbitScope asteroid mode" width="49%" />
  &nbsp;
  <img src="images/image3.png" alt="OrbitScope screenshot" width="49%" />
</p>

## Key Features

- **Textured, Self-Rotating Planets**: Earth, Mars, Jupiter, and every other planet render with real surface imagery and spin on their own axis
- **Asteroid Mode**: Press T to isolate a single planet, starting with Earth. Only that planet, its real position, and the real orbital paths of every asteroid currently approaching it are shown
- **Never Lose the Planet**: When you're zoomed into a single asteroid at true scale, an on-screen arrow points toward the planet whenever it drifts out of view, so you can always find your way back
- **Live Data, Loaded in the Background**: Fetching real close-approach and orbital data from JPL never freezes the app, it loads on a background thread while you keep flying around

## Technologies Used

- **C++** and **C++ standard threading**: Background loading of asteroid data so the app never freezes
- **OpenGL** with multisampled anti-aliasing
- **MongoDB C++ Driver (mongocxx / bsoncxx)**: Compiled from source via vcpkg
- **NASA JPL Small-Body Database Close Approach API** and **NASA Small-Body Database API**: Live asteroid data sources
- **GLAD**: OpenGL function loader
- **GLM**: Vector and matrix math
- **Dear ImGui**: All on-screen panels and buttons
- **stb_image**: Planet, ring, and asteroid texture loading

## Note on scale

Planet sizes and orbital distances in the main view are deliberately not astronomically exact, real distances between planets are so vast that an exact model makes every planet an invisible dot. Instead, planets are spaced out generously and readably, the same tradeoff most solar system illustrations make. Asteroid mode, by contrast, positions the featured planet and its real asteroids using genuine AU-based coordinates from JPL, so that a real close approach is shown at its real relative distance from the planet.

## Prerequisites

- A C++ compiler (portable MinGW GCC works, no admin rights required)
- CMake 3.20 or later
- [vcpkg](https://github.com/microsoft/vcpkg), used to build the MongoDB C++ driver
- A MongoDB Atlas cluster
- Planet, ring, and asteroid texture images in `resources/textures/`

## Installation

**Clone the repository:**

**Install a C++ toolchain and vcpkg, then the MongoDB driver:**

git clone https://github.com/microsoft/vcpkg.git
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg install mongo-cxx-driver:x64-mingw-dynamic --host-triplet=x64-mingw-dynamic
cd ..

**Configure MongoDB:**
Create a free MongoDB Atlas cluster and copy its connection string

**Build:**

cmake -S . -B build -G "MinGW Makefiles" -DCMAKE_TOOLCHAIN_FILE=path/to/vcpkg/scripts/buildsystems/vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-mingw-dynamic -DVCPKG_HOST_TRIPLET=x64-mingw-dynamic
cmake --build build

Run from the project root, not from inside `build/`, since shaders and textures load using relative paths.

## Controls Reference

| Key | Action |
|---|---|
| W A S D | Fly the camera (always active) |
| Left Shift | Sprint |
| Mouse | Look around |
| Scroll | Zoom |
| Left Alt | Free the mouse cursor to click on-screen buttons |
| Space | Pause / resume time |
| + / - | Increase / decrease speed |
| R | Reset simulation |
| O | Toggle orbit paths |
| T | Enter or exit asteroid mode |
| Tab | (Asteroid mode) switch which planet you're viewing |
| Up / Down | (Asteroid mode) pick an asteroid; camera centers on it |
| H | Print controls to console |
| Escape | Quit |

## Project Structure

- **src/application**: `Application`, owns the window, the game loop, and mode switching between overview and asteroid mode
- **src/rendering**: `Renderer`, `Shader`, `Camera`, `Texture`, `ImGuiLayer`
- **src/models**: `Planet`, `SolarSystem`, `PlanetRecord`, `AsteroidRecord`, `AsteroidOrbitalElements`
- **src/simulation**: Orbital math (curated overview and real Keplerian asteroid math), asteroid list state
- **src/data**: MongoDB access, JPL's two APIs, the low-level HTTP client
- **external**: GLAD, stb_image
- **resources**: Shaders and textures

## License

MIT License.

## Acknowledgments

- NASA and the Jet Propulsion Laboratory, for the Small-Body Database Close Approach API and Small-Body Database API

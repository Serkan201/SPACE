

Uses **OpenGL** as the graphics API that actually draws. You give it your pixels as a texture, then draw that texture to the screen.



Uses **GLFW** to create the window, handle keyboard/mouse and manage the OpenGL context.

```brew install glfw```

```
SPACE/
├── src/
│   └── main.cpp
├── include/
│   └── your_project_header.h
├── external/
│   └── glad/
│       ├── include/
│       │   └── glad/
│       │       └── glad.h
│       └── src/
│           └── glad.c
├── build/
├── bin/
└── CMakeLists.txt
```
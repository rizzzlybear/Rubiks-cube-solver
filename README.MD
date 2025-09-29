# Rubik's Cube Solver (Browser-based)

A simple Rubik’s Cube simulation & solver written in pure HTML + JavaScript.  
Features:
- Object-oriented cube model
- Manual face rotations (U, D, L, R, F, B with ', 2)
- Random scramble generator
- Step-by-step solver (inverse of scramble/history)
- Visual cube rendering (uses getCubeSvg() if provided, else SVG fallback)

## How to Run
1. Clone or download this repo.
2. Open `index.html` in your browser:
   - Double-click the file, OR
   - Use VS Code + **Live Server** extension for auto reload.
3. Interact with the cube:
   - **Scramble** → randomize
   - **Manual moves** → click buttons or type sequence
   - **Solve by Inverse** → watch it solve step-by-step
   - Timeline shows all steps with cube visuals

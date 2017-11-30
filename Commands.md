# Commands

The following is a list of all supported
commands in DRAK-0 scripts:
- [ChaiScript][chaiscript] Standard Library
- Most of [Lua][lua]/[LuaJIT][luajit] Standard Library
- [[btn(id)|Commands-Btn]] => Returns true if the indicated button is currently pressed
- [[circ(x0, y0, rad, col)|Commands-Circ]] => Draws a filled circle
- [[circb(x0, y0, rad, col)|Commands-Circb]] => Draws a circle border
- [[cls(col)|Commands-Cls]] => Clears the screen with the indicated color
- [[exit()|Commands-Exit]] => Exits the game
- [[line(x0, y0, x1, y1, col)|Commands-Line]] => Draws a line
- [[mbtn(id)|Commands-Mbtn]] => Returns true if the indicated mouse button is currently pressed
- [[memcpy(dest, src, len)|Commands-Memcpy]] => Copies console ram from src to dest
- [[memset(dest, val, len)|Commands-Memset]] => Sets values in console ram at dest to val
- [[mpos(axis)|Commands-Mpos]] => Returns mouse's position along the indicated axis
- [[peek(addr)|Commands-Peek]] => Returns byte value at addr in console ram
- [[pix(x, y, color)|Commands-Pix]] => If color != -1: Sets the color of the indicated pixel to color; else: returns the color of the indicated pixel
- [[poke(addr, val)|Commands-Poke]] => Sets byte value at addr in console ram to val
- [[random() or random(n) or random(m, n)|Commands-Random]] => Operates exactly like Lua's `math.random` except uses the power of C++11's std::random capability (AKA a Mersenne Twister PRNG)
- [[rect(x, y, w, h, col)|Commands-Rect]] => Draws a filled rectangle
- [[rectb(x, y, w, h, col)|Commands-Rectb]] => Draws a rectangle border
- [[rgb(r, g, b, mode)|Commands-Rgb]] => If mode == 0: r, g, and b are values from 0-3; else if mode == 1: r, g, and b are values from 0-255. Returns closest palette entry. **NOTE: Only behaves like expected when using builtin palette**
- [[sidx(p, x, y)|Commands-Sidx]] => Returns the sprite index of the sprite on page p at cell (x,y)
- [[spr(idx, x, y, ck)|Commands-Spr]] => Draws a sprite to the screen
- [[time()|Commands-Time]] => Returns the number of milliseconds that have passed since the console started up
- [[trace(msg)|Commands-Trace]] => Outputs text to the console/terminal

[chaiscript]: https://chaiscript.com
[lua]: https://www.lua.org
[luajit]: https://github.com/LuaJIT/LuaJIT

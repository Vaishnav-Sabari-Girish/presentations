---
theme: 
  name: terminal-dark
  override: 
    footer: 
      style: template
      left: "Vaishnav-Sabari-Girish"
      right: "{current_slide} / {total_slides}"
---

<!--new_lines: 3-->
<!--no_footer-->

![image:width:55%](./assets/logo.png)

<!--alignment: center-->

---

_Rust Bangalore Meetup_

**ComChan**: A Terminal-first serial monitor in Rust

<!--new_lines: 2-->

`@Vaishnav-Sabari-Girish`  |  `vaishnav.is-a.dev`

<!--end_slide-->

What is ComChan
---

1. Terminal-first serial monitor written in Rust.
2. Designed for Embedded Engineers who love the terminal more than the Arduino IDE or VSCode (PlatformIO).
3. Logging, Plotting, Replay, Telemetry (3D) and dual view.
4. Rhai/Lua Scripting
5. Works with UART, `defmt` and BLE.


![image:width:30%](./assets/rat-noted.gif)

<!--end_slide--> 

The Basic Embedded Development Loop
---

<!--column_layout: [1, 1]-->
<!--column: 0-->

```mermaid +render +width:100%
flowchart TD 
  A["Write Firmware"] --> B["Flash Device"]
  B --> C["Read Logs"]
  C --> D["Debug"]
  D --> A
```

<!--column: 1-->
<!--jump_to_middle-->

This loop happens 100's of times

<!--end_slide-->

The Problem
---

<!--column_layout: [1, 1]-->
<!--column: 0-->

## Existing Tools 

1. Arduino Serial Monitor (Bundled with the Arduino IDE)
2. PuTTY
3. `minicom` / `picocom`
4. Serial Plotter GUI's

<!--new_lines: 1-->

## Common Problems

1. Too many windows (pun intended)
2. Poor Binary Support (Most of the GUI apps are developed for Windows)
3. Limited features (Mostly only Serial console)
4. Have to switch windows to see the output.

<!--column: 1-->

![image:width:100%](./assets/cli_vs_gui.jpg)

<!--end_slide-->

Why I built ComChan
---

## Design Goals

1. Terminal-first
2. Fast
3. Reliable
4. Config-file based workflow
5. Rhai/Lua Scripting support (Write, or read serial logs from a script allowing for automation)

<!--new_lines: 1-->

> [!IMPORTANT]
> Build a serial monitor that I can actually use.

![image:width:100%](./assets/lethimcook-invert.gif) 

<!--end_slide-->

High-Level Architecture
---

```mermaid +render +width:100%
flowchart TD
  A[Serial Port] --> B[Render Thread]
  B --> C[Message Channel]
  
  C --> D[UI]
  C --> E[Logger]
  C --> F[CSV Export]
  C --> G[Plotter] --> H[Export Plot]  
```

<!--end_slide-->

Why Rust ?
---

1. Memory Safety
2. Concurrency is easy
3. Excellent libraries for creating CLI (`clap`, `clap_complete`) and TUI (`ratatui`) applications.
4. `rhai` is built to be used with Rust.

## Major Crates
```text
serialport          (Serial Port functions)
mpsc                (Inter-thread communication)
ratatui             (TUI)
clap                (CLI)
crossterm           (Backend)
plotters            (SVG Export)
ratatui_ratty       (For 3D Telemetry)
ratatui_wireframe   (Custom crate for 3D wireframes)
rhai                (External Scripting support - Rhai)
mlua                (External Scripting support - Lua (5.4))
```

## Goals 

<!--column_layout: [1, 1]-->
<!--column: 0-->
- High Throughput
- Low Latency
- Scriptable

<!--column: 1-->
- No UI freeze

<!--end_slide-->

Concurrency Model
---


```mermaid +render +width:100%
flowchart TD
    A[Serial Reader] --> B[Channel]
    B --> C[Main Event Loop]
    C --> D[UI]
    C --> E[Plotter]
    C --> F[Logger]
    G[ComChan API] --> H[Rhai/Lua Script]
    D --> G
    E --> G
    F --> G
```

<!--end_slide-->

How I improved performance in some aspects
---

<!--alignment: center-->
<!--new_lines: 3-->

| Problems   | Solution                       |
| ---------- | ------------------------------ |
| Large Logs | Ring Buffers                   |
|            |                                |
| Excess allocations and cloning | `Cow<str>` |
|            |                                |
| Slow redraws | Incremental Rendering        |
|            |                                |
| Blocking operations | Worker Threads        |


<!--end_slide-->

Building the Terminal Experience
---

<!--column_layout: [2, 1]-->
<!--column: 0-->
<!--new_lines: 1-->

![image:width:40%](./assets/rhai-logo.png)
<!--new_lines: 1-->
- **`ratatui`**: Responsive, dynamic layouts and plots
- **Data Views**: `pretty_hex` (Hex view)
- **3D Wireframes**: `ratatui_wireframe` (Custom crate)
- **3D objects**: `ratatui_ratty` crate with the `ratty` terminal.
- **Zephyr shell**: Native `CTRL+L` support and UART shell support

<!--new_lines: 1-->

![image:width:100%](./assets/lua-logo.png)

<!--column: 1-->
<!--alignment: center-->

![image:width:100%](./assets/ratatui-spin.gif)

![image:width:100%](./assets/ratty-logo.gif)

<!--end_slide-->

Power Users and Productivity
---

<!--column_layout: [1, 1]-->
<!--column: 0-->
## Configuration and control

- **TOML-Based config**: Setup once, run anywhere. Can also be added to dotfiles for a reproducible setup.
- **Recovery**: Restarts the session even if the hardware is disconnected and re-connected.
- **Session Replay**: Replay previous sessions with the exact timing using `.log` or `.csv` files of the previous session.
- **Rhai Scripting**: Use `rhai` to create scripts which uses the `comchan` scripting API. This can be used for automating tasks like Serial Write or read.
- **Lua Scripting**: Use `lua` (5.4) to create scripts which uses the `comchan` scripting API. This can be used for automating tasks like Serial Write or read.

<!--column: 1-->

## Data Export

- **Live streaming**: Dump data into `.log` and `.csv` files.
- **SVG Export**: Export the plot to SVG.

<!--end_slide-->

Developer Experience (DX)
---

<!--column_layout: [3, 2]-->
<!--column: 0-->

## Smoothing the edges

- **Completions**: Provides shell completions for all major shells (`bash`, `zsh`, `fish`, `elvish`, `pwsh`, `nu`). This is done using `clap_complete`.
- **Switching modes**: Users can switch between the monitor and the plotter modes for better debugging via signals if required.

<!--new_lines: 2-->

## Simulate Mode

Don't have hardware, but wanna test `comchan` ?

Well, using the `--simulate` flag generates mock sensor data, allowing users to test `comchan` and most of it's features, without needing actual hardware.

<!--column: 1-->

<!--new_lines: 3-->

![image:width:100%](./assets/rat-point.gif)

<!--end_slide-->

Advanced 
---

## 3D Telemetry

- **Custom 3D renderer (Very minimal)**: Visualizes IMU spatial rotations natively, with almost 0 lag (`pitch`, `yaw`, `roll`).
- Powered by `ratatui_wireframe`
- Fast braille 3D model rendering (Default).
- 3D model (`.obj`) rendering (Using the `ratty` terminal emulator and `ratatui_ratty` crate).


![image:width:100%](./assets/crab-rave.gif)

<!--end_slide-->

## Scripting

- **Rhai** Scripting allows users to write external scripts that can communicate with an existing `comchan` session and do things like Serial Writes, or Data Transformation without having to change the Embedded Code.
- **Powered by Rhai**: An Embedded Scripting Language and engine for Rust.
- **Lua** Scripting allows users to write external scripts that can communicate with an existing `comchan` session and do things like Serial Writes, or Data Transformation without having to change the Embedded Code.
- **Powered by Lua**: Lua is a powerful, efficient, lightweight, embeddable scripting language.

Run using this command:

```bash
# Rhai Script
comchan --script telemetry.rhai

# Lua Script
comchan --script telemetry.lua
```

<!--end_slide-->

```rust
// telemetry.rhai
fn on_start() {
    this.fan_on = false;
    comchan::log("telemetry.rhai loaded");
}

fn on_serial(line) {
    if !line.starts_with("Temperature:") { return; }
    let fields = line.split(",")[0].split(":");
    if fields.len() < 2 { return; }

    let raw = fields[1];
    raw.trim();

    let temp = 0.0;
    try {
        temp = parse_float(raw);
    } catch {
        return;
    }
    comchan::plot("temp_c", temp);

    if temp > 40.0 && !this.fan_on {
        this.fan_on = true;
        comchan::log("too hot: " + temp);
        comchan::write("FAN:ON\n");
    } else if temp < 35.0 && this.fan_on {
        this.fan_on = false;
        comchan::log("cooled down: " + temp);
        comchan::write("FAN:OFF\n");
    }
}
```

<!--end_slide-->

```lua
-- telemetry.lua
local fan_on = false

function on_start()
	comchan.log("telemetry.lua loaded")
end

function on_serial(line)
	local raw = line:match("^Temperature:([^,]*)")
	local temp = raw and tonumber(raw)
	if not temp or temp ~= temp or temp == math.huge or temp == -math.huge then
		return
	end

	comchan.plot("temp_c", temp)

	if temp > 40.0 and not fan_on then
		fan_on = true
		comchan.log("too hot: " .. temp)
		comchan.write("FAN:ON\n")
	elseif temp < 35.0 and fan_on then
		fan_on = false
		comchan.log("cooled down: " .. temp)
		comchan.write("FAN:OFF\n")
	end
end
```

<!--end_slide-->

Ratatui-Wireframe crate
---

## Features 

- **Zero-dependency braille 3D**: Pure math projecting to braille characters.
- **Dynamic Orientation**: Real-time pitch, yaw and roll integration.
- **Built-in models**: Cube, Tetrahedron and Octahedron.
- **Custom loading**: Uses a custom `.wrfm` format. (Very similar to `.obj`)
- **Renders 3D models**: via `ratty` terminal and `.obj` files.


## Code Example

```rust +line_numbers
use ratatui_wireframe::{WireframeWidget, model::Model};
use ratatui::style::Color;

let my_model = Model::cube();

let wireframe = WireframeWidget::new(pitch, yaw, roll)
    .title("3D telemetry")
    .color(Color::Cyan)
    .model(my_model);

f.render_widget(wireframe, layout);
```

<!--end_slide-->

Wrfm (V2) File format
---

This is a custom file format defined to render braille 3D wireframes in the terminal using `ratatui_wireframe` crate. 

## Example `wrfm` file 

```obj +line_numbers
wrfm 2
vertices 3   edges 2

v 0 1 0
v -1 0 0
v 1 0 0

e 0 1
e 0 2
```

## Implementation using `ratatui_wireframe`

```rust +line_numbers
let model = Model::from_wrfm(file);
let wf = WireframeWidget::new(p, y, r)
    .title("Custom 3D braille model")
    .color(Color::Green)
    .model(model);

f.render_widget(wf, layout);
```

<!--end_slide-->
<!--jump_to_middle-->

Live Demo
---

<!--end_slide-->

Links and Mentions
---

## Links

1. **Repository**:                https://github.com/Vaishnav-Sabari-Girish/ComChan
2. **Wiki**:                      https://github.com/Vaishnav-Sabari-Girish/ComChan/wiki
3. **Blog Post**:                 https://blog.vaishnavs.is-a.dev/comchan
4. **Ratty Terminal Emulator**:   https://github.com/orhun/ratty
5. **Wrfm**:                      https://github.com/lenitain/wireforge/tree/main/crates/wrfm

<!--new_lines: 2--> 

## Mentions 

1. [Orhun Parmaksiz](https://github.com/orhun): Current maintainer of `ratatui` and developer of the `ratty` terminal emulator.
2. [lenitain](https://github.com/lenitain): Current Maintainer of `wrfm` file format.
3. [Rhai](https://rhai.rs): Embedded Scripting Language and Engine for Rust
4. [Lua](https://www.lua.org/about.html): A lightweight, powerful, efficient, embeddable, Scriptable language.

![image:width:100%](./assets/rat-alien-dance.gif)

<!--end_slide-->

ComChan in the Wild
---

![image:width:70%](./assets/orhun_berlin.png)

<!--alignment: center-->

https://www.youtube.com/watch?v=SGR5qBdwk30

<!--end_slide-->

Questions ?
---

<!--alignment: center-->
Thank you for coming to the talk !

![image:width:100%](./assets/ty.png)

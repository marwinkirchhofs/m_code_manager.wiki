About Xilinx tools: The flow defaults to Vivado, but assuming that the commands are the same, it should generally work with Vitis as well (untested). I have never used ISE, so I cannot make any statement about that. For the sake of simplicity, I'll use 'Vivado' as a synonym for 'Xilinx tool' in this documentation, because that is what I have tested and what I still expect to be the most commonly used tool.

Tested with:
- Xilinx Vivado 2019.1
- Verilator 5.022
- gtkwave 3.3.118
- Python 3.10

# Concept/Workflow

From a high level perspective, the code manager offers the following features:

- generate and manage/update an FPGA toolchain project
    - top module for hardware build
    - part and board part definition
    - open tool cli/gui loading project-management commands - for example to read source files or generate described vendor-specific IPs
- xilinx IP generation for integration in RTL code, based on simplified tcl dictionaries
- third-party RTL simulation (currently implemented: verilator)
- load board-specific universal constraints file from local database
- full project creation, simulation, build and run make flow
- automatic generation and integration of Xilinx debug cores (ILA/VIO) based on [signal definitions in modules](https://github.com/marwinkirchhofs/m_code_manager/wiki/Code-Manager-%E2%80%90-HDL/_edit#xip_ctrl)
    - scripting environment for connecting to auto-generated VIO cores

planned features:

- generating and updating module instantiation code
- VHDL support for all features that are currently SystemVerilog-only
- git status for exported hardware versions (such that the code/repo status which belongs to a hardware version is reproducible)
- integration of Xilinx SDK features (at least standalone application, not sure yet about embedded Linux)

## Requirements and Limitations

- Since there is no support yet for Xilinx SDK integration, I assume that the generated project/environment "as is" can not handle Zynq devices, because afaik those need the PS to at least start up (untested).
- All rtl source files need to reside directly in the `rtl` directory. It is planned to implement support for subdirectories as well in the near future.
- The `xip_ctrl` command currently only has Verilog/SystemVerilog support, but not VHDL.
- For the `project` command, currently only `xilinx` is implemented. The `lattice` option exists for testing the functionality of the subcommand argparsing automation, and as a reminder for myself to dive into non-Xilinx FPGAs at some point.

## Make/Vivado commands

The generated project is makefile-driven. Next to that, the generated scripts contain tcl commands that are accessible from within Vivado/Vitis if the project is opened via the according make command

### make

- project management
    - `project` - create or update vendor tool project
    - `open`/`open_gui`
    - `xips`/`xip_ctrl`
- `lint`/`vl_lint`
- simulation
    - `sim` - generic target to link to the simulator target of your choice (default is `vl_sim`)
    - `vl_sim` - run verilator build and simulation for the current `sim_top` module in the project configuration (`config` command)
- build
    - `vl_start_gui` - after successful verilator simulation, open the waveform output in gtkwave (gtkwave is invoked such that it auto-saves the waveform configuration and loads the last one)
    - `build` - run hardware build (currently has bugs in combination with xilinx IP generation/build - revert to running synthesis, implemenation and bitstream generation from within the open vivado project and then export the generated hardware files using `make manage_hw_builds`)
    - `manage_hw_builds` - manage hardware build versions
- run
    - `run`
    - `program_fpga`

### Vivado/Vitis

### VIO ctrl

Connecting to (one of the) [generated VIO cores](https://github.com/marwinkirchhofs/m_code_manager/wiki/Code-Manager-%E2%80%90-HDL/_edit#xip_ctrl) happens from a separate terminal (see `make` commands). From within the invoked Vivado command line instance, generic read/write commands are available as follows. Assuming that the connected VIO was derived from the following signal definitions:

```v
logic                           vio_ctrl_clk;
logic   [1:0]                   vio_ctrl_in_switches;   // radix=binary
logic   [3:0]                   vio_ctrl_out_red_leds;  // radix=hex init=1
```
we can access the fields as follows:
```tcl
mcm_vio_read switches
mcm_vio_read red_leds
mcm_vio_write red_leds a
mread switches
mwrite red_leds 8
```

`mread/mwrite` are aliases to `mcm_vio_read/mcm_vio_write`.

The respective tcl file is `scripts/vio_ctrl.tcl`. If you want a more sophisticated interface, it is recommended to add it to this file, relying on the `mcm_vio_read/write` API. Examples are provided at the bottom of the file.

It works best if your hardware is connected before you run `make run_hw_ctrl` (only local connections are supported, I think). Upon loading, the script initializes the internal connection to the vivado hw server, then to the debug core, and initializes some script-wide objects. If you first started the script and then connected the hardware, try running `mcm_vio_init`.

# Code Manager Commands

## Overview

As a quick reference, the following table provides an overview of the commands that are available with the hdl code manager. For details and options that go with the commands, refer to the next section

| Command | subcommands | Action |
| --- | --- | --- |
| project | xilinx, lattice | create a new project for the specific vendor toolchain or act on an existing one |
| config | | update (or create) project variables like the synthesis and simulation top level module or the hardware part |
| xip_ctrl | | automatically generate xilinx debug cores (see command details) |

## Details

### project

### config

As described above, a lot of the generated scripts share project configuration via the `project_config.json`. The `config` command is the recommended interface to this file. That is because, for any configuration parameter that needs immediate further action, it invokes the respective generated script. For instance, if you change the project top synthesis top module, the change should be populated to the vivado project.

#### Options

(all arguments are optional)
* `--top <module_name>` - set the top module for hardware builds
* `--sim_top <module_name>` - set the top module for hardware simulation (regardless of the simulator)
* `--part <part_identifier>` - set the part for a (xilinx) project (in the future also for other vendor projects, but currently only xilinx is supported). The part identifier is exactly the same as you would pass to `set_part` in vivado
* `--board_part <board_part_identifier>` - If you are using a development board that vivado has support files for, specify it here (translates to `set_property board_part ... [current_project]` in vivado). However, for convenience, here it is sufficient to specify a unique board identifier like `zedboard`. The vivado project update script will look for known boards matching `board_part_identifier` and select the latest revision match (of course you can also give the entire specifier as `get_board_parts` returns it in Vivado, in case you want a specific revision). (You need to have the board files available in your vivado installation, the script will not attempt to download them)
* `--hw_version <hw_version>` - specify the hardware version, out of the exported hardware versions (see above TODO link to make manage\_hw), which should be used for programming the FPGA and for connecting to one of the generated VIO cores.
* `--simulator <simulator>` - (FUTURE) specify the simulator that should be used by the `testbench` command (if none is passed there). Note that you can still invoke different simulators through the respective make targets, regardless of the content of this configuration parameter.
* `--xil_tool <tool>` - pass the xilinx that needs to be used for doing the project update, in case any configuration variable has been changed that requires a project update. Defaults to "vivado", so you only have to take action if you use "vitis" (or ISE...).
* `--vio_top <module_name>` - set the module that the generated vio interface should connect to upon invoking (`make run_hw_ctrl`). As explained in (xip_ctrl)[https://github.com/marwinkirchhofs/m_code_manager/wiki/Code-Manager-%E2%80%90-HDL/_edit#xip_ctrl], theoretically every module can have a generated vio core that the scripting environment can connect to. Set this configuration **before** running `make run_hw_ctrl`. If you want to change the module you connect to, the easiest way is to exit the interactive vivado session, change the project configuration and the re-run `make run_hw_ctrl`.
* `--no_xil_update` - keep the tool from performing a xilinx project update, regardless of which project configuration variables you touch.

### xip_ctrl

The code manager has a functionality to automatically derive Xilinx ILA and VIO debug IP cores from signals in any module which follow a specific naming convention. The command also generates description files for those cores in the format that is given above for integrating Xilinx IPs. Additionally, the generated cores are instantiated in the respective rtl files. The following listing gives an example of how to name signals that are detected as connections to a debug core, and of the instantiations that will be generated:

```v
logic                           vio_ctrl_clk;
logic   [1:0]                   vio_ctrl_in_switches;   // radix=binary
logic   [3:0]                   vio_ctrl_out_red_leds;  // radix=hex init=1
logic   [3:0]                   vio_ctrl_out_blue_leds; // radix=hex init=f
logic                           ila_ctrl_main_clk;
logic   [3:0]                   ila_ctrl_main_leds; // trigger_type=both
logic                           ila_ctrl_ancilla_clk;
logic                           ila_ctrl_ancilla_switches; // trigger_type=both
logic   [3:0]                   ila_ctrl_ancilla_buttons; // trigger_type=both

// connect debug core signals to module signals
assign vio_ctrl_clk = sysclk_100;
assign vio_ctrl_in_switches = i_switches;
assign o_red_leds = vio_ctrl_out_red_leds;
assign o_blue_leds = vio_ctrl_out_blue_leds;
assign ila_ctrl_main_clk = sysclk_100;
assign ila_ctrl_main_leds = o_leds;
assign ila_ctrl_ancilla_clk = sysclk_100;
assign ila_ctrl_ancilla_switches = i_switches[0];
assign ila_ctrl_ancilla_buttons = i_buttons;
```

The `assign` statements don't take part in generating the debug cores themselves, but they are necessary to connect the naming convention-driven signals to the actual signals that you have in your design.
With these signals being defined in a module named `top` (actually in a file `top.sv`, it is assumed that the module name follows the file name), the following code will be added to the bottom of this very file (and will replace an older auto-generated definition of debug cores if there is one):

```v
/* --- GENERATED CODE --- */
xip_ila_ctrl_top_main inst_xip_ila_ctrl_top_main (
    .clk                    (ila_ctrl_main_clk),
    .probe0             (ila_ctrl_main_leds)
);

xip_ila_ctrl_top_ancilla inst_xip_ila_ctrl_top_ancilla (
    .clk                    (ila_ctrl_ancilla_clk),
    .probe0             (ila_ctrl_ancilla_switches),
    .probe1             (ila_ctrl_ancilla_buttons)
);

xip_vio_ctrl_top inst_xip_vio_ctrl_top (
    .clk                    (vio_ctrl_clk),
    .probe_in0              (vio_ctrl_in_switches),
    .probe_out0             (vio_ctrl_out_red_leds),
    .probe_out1             (vio_ctrl_out_blue_leds)
);
/* ---------------------- */
endmodule
```

(I advise to restrict auto-generated debug cores to modules that only have a single occurrence in your design. I have not tested it, but anything else seems very likely to me to break the flow at one or the other point)

A few properties of how that flow is implemented:

- Each module can have an arbitrary number of ILA cores, but only up to one VIO core. The reason is that ILAs only work if all of their signals are in the same clock domain as the clock driving the ILA itself. Therefore, to support multi-clock domain systems, you need to support multiple ILAs. The VIO on the other hand is intended to be a "shortest time to chip FPGA human interaction interface". While the VIO core does have a clock, any signal that it observes or drives should only be dynamic at "human-speed levels" (like switches or status signals). Therefore, the implementation assumes that from any system clock's perspective, these signals are practically static. Under that assumption, metastability at the VIO ports doesn't really matter and signals of different clock domains can just be connected to one ILA. Of course Vivado will warn you that there are no `false_path` constraints defined. It is planned for the command to auto-generate these constraints as well in the future, but effectively it shouldn't make a functional difference (apart PnR maybe running a little faster).

#### Options
(all arguments are optional)
* `--target <target>` - specify the target module on which the command should operate (module name, not file name, but again, the module name is expected to follow the file name). You need to be in the project top level directory, and the module file needs to reside in a valid project rtl location. If `target` is not specified, the current top module is chosen as specified in the `project_config.json`.
* `--print_signal_formats` - if this argument is present, instead of performing any operations, the command only prints out the signal naming convention for debug core signals. That's handy if you have forgotten them and it should often be quicker than looking them up in the wiki.

## Random Usage Notes

Some notes which I thought might be useful on how one can use the code manager (or how I use it), that didn't really fit anywhere else:

- the `project` is set up in a way that it always prompts you per file before overwriting it. So suppose you didn't have the correct board universal constraints file ready when creating a project, or you switched to a different board and now you want to load the constraints file for that board. From within the existing project, you can just run `project ...` again with the `--board ...` option, and decline touching any of the existing files. That will get you the constraint file, if it is present (the constraint file gets not (yet) loaded when setting a new board via the `config` command)
- slight dependency errors can occur when creating the project via `make project` and some project properties are already or not yet set up. The project will still be generated, just not fully configured. I haven't put the time into clearing all of that and carefully understanding which combinatios work out-of-the-box and which don't. Try completing/updating the configuration via the code manager's `config` command, and then run `make project` again. That mostly did it for me.
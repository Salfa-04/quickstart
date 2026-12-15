# Rust Embedded Quickstart Template

A `cargo-generate` template for Rust embedded projects on STM32 chips. It includes Embassy, Defmt, and Probe-rs configurations.

## Features

- **Configuration**: Sets the target architecture based on the chip model.
- **Embassy**: Includes Embassy Executor and common components.
- **Defmt**: Includes `defmt` and `defmt-rtt` logging with RTT support.
- **Structure**: Organized into `controller`, `system`, and `tasks` modules.
- **Debugging**:
  - **Probe-rs**: Configured as the default runner.
  - **OpenOCD**: Optional OpenOCD configuration.
  - **RTT Forwarding**: Optional RTT log forwarding.

## Prerequisites

Before using this template, please ensure the following tools are installed. On Arch Linux:

```bash
pacman -S rustup           # Rust toolchain
rustup default stable

pacman -S cargo-generate   # cargo-generate
pacman -S probe-rs         # probe-rs
pacman -S openocd          # OpenOCD (Optional)
```

## Quick Start

Generate a new project using the following command:

```bash
cargo generate --git https://github.com/Salfa-04/quickstart --name my-project
```

### Interactive Configuration

During the generation process, you will need to answer the following questions:

1. **Target Chip**: Enter your target chip model (e.g., `stm32g473re`). The template will automatically identify the chip series and set the correct compilation target.
2. **Include RTT Forwarding Support?**: Choose whether to include RTT log forwarding support.
   - If enabled, enter the **RTT Server Address** (e.g., `127.0.0.1:1008`).
3. **Include OpenOCD Configuration Files?**: Choose whether to generate the OpenOCD configuration files.
   - If enabled, select the corresponding configuration file (e.g., `stm32g4x.cfg`).

## Project Structure

The generated project contains the following main parts:

```text
.
├── Cargo.toml              # Workspace configuration
├── .cargo/config.toml      # Build and run configuration (Auto-generated Target and Runner)
├── utils/                  # Common utility library (Initialization, macros, etc.)
└── <project-name>/         # Your application crate ("application-crate")
    ├── Cargo.toml
    ├── Embed.toml          # probe-rs configuration
    ├── build.rs
    └── src/
        ├── main.rs         # Program entry point
        ├── controller/     # Control logic
        ├── system/         # Hardware abstraction and system configuration (GPIO, Clock, Interrupts, etc.)
        └── tasks/          # Async tasks (Blinky, Health check, etc.)
```

## Build & Run

### Initialize

After generating the project, you need to configure the RCC clock tree for your target chip in `utils/src/init.rs`. Inside `sys_init()`, replace the placeholder code with the clock configuration for your chip (matching its HSE frequency, PLL settings, etc.), then call `init(config)`. Here is an example for STM32G473:

```rust
let peripherals = {
    let mut config = Config::default();
    config.enable_debug_during_sleep = true;
    config.enable_ucpd1_dead_battery = false;

    let rcc = &mut config.rcc;
    let mux = &mut rcc.mux;

    rcc.boost = true;
    rcc.low_power_run = false;

    rcc.hsi = false; // HSI = 16MHz
    rcc.hsi48 = Some(rcc::Hsi48Config {
        sync_from_usb: false,
    });

    rcc.hse = Some(rcc::Hse {
        freq: mhz(12), // HSE = 12MHz
        mode: rcc::HseMode::Oscillator,
    });

    rcc.pll = Some(rcc::Pll {
        source: rcc::PllSource::HSE,  //  12MHz
        prediv: rcc::PllPreDiv::DIV3, //   4MHz
        mul: rcc::PllMul::MUL85,      // 340MHz

        divr: Some(rcc::PllRDiv::DIV2), // 170MHz
        divq: Some(rcc::PllQDiv::DIV2), // 170MHz
        divp: Some(rcc::PllPDiv::DIV2), // 170MHz
    });

    rcc.sys = rcc::Sysclk::PLL1_R; // 170MHz
    rcc.ahb_pre = rcc::AHBPrescaler::DIV1; // 170MHz
    rcc.apb1_pre = rcc::APBPrescaler::DIV1; // 170MHz
    rcc.apb2_pre = rcc::APBPrescaler::DIV1; // 170MHz

    rcc.ls = rcc::LsConfig::default_lsi(); // LSI = 32kHz
    mux.adc12sel = rcc::mux::Adcsel::PLL1_P; // 170MHz
    mux.adc345sel = rcc::mux::Adcsel::PLL1_P; // 170MHz
    mux.fdcansel = rcc::mux::Fdcansel::PLL1_Q; // 170MHz
    mux.clk48sel = rcc::mux::Clk48sel::HSI48; // 48MHz
    mux.rtcsel = rcc::mux::Rtcsel::LSI; // 32kHz

    init(config) // SysClock = 170MHz
};
```

### Build an Executable

To build an executable, use the following command:

```bash
cd /path/to/application-crate

cargo build
# Or use the alias
cargo b
```

### Using Probe-rs (Recommended)

The template configures `probe-rs` as the runner by default.

- **Run in Debug Mode**:

  ```bash
  cargo run
  # Or use the alias
  cargo r
  ```

- **Run in Release Mode**:

  ```bash
  cargo run --release
  # Or use the alias
  cargo rr
  ```

### Using OpenOCD

If you chose to generate OpenOCD configuration:

- Start OpenOCD:

   ```bash
   openocd -f openocd.cfg
   ```

- Flash and Run the Program:

   ```bash
   openocd -f <project-name>/openocd.cfg
   ```

   *(Note: You may need to modify the runner configuration in `.cargo/config.toml` to work with GDB/OpenOCD)*

## FAQ

- **Which chips are supported?**
  Currently, the script supports common STM32 series (F0, F1, F3, F4, F7, G0, G4, H7, L0, L4, U5, etc.). If you encounter an unsupported chip, please check `prehooks.rhai` or manually modify the generated `.cargo/config.toml`.

- **Atomic CAS is required but unavailable?**
  This may be because the chip does not support atomic CAS. You can replace the `require-cas` feature with `critical-section` or `unsafe-assume-single-core` in `utils/Cargo.toml` to resolve this issue.

# Zynq IP Creation (Lab 4)

Three ways of building a custom IP for the Zynq-7000 and hooking it up to the PS, done for the HW/SW Codesign course at HCMUTE. Target board is the ZedBoard (`xc7z020clg484-1`), tools are Vivado/Vitis 2025.2 and MATLAB/Simulink HDL Coder.

| Part | What | Where |
|---|---|---|
| 4A | Hand-written AXI4-Lite LED controller IP that drives `LEDs_out[7:0]`. The test app counts 0–255 on the LEDs. | `ip_repo/led_controller_1_0/`, `led_controller/` |
| 4B | LMS adaptive filter modelled in Simulink, turned into an AXI4-Lite IP core with HDL Coder. | `hdl_coder_lms/` |
| 4C | NCO (sine LUT, `ap_fixed<16,2>`) written in C++ and synthesized with Vitis HLS. | `hls_nco/` |

The full write-up (in Vietnamese) is in [`docs/lab4-report.pdf`](docs/lab4-report.pdf).

## Notes

- **4A**: `led_controller/led_controller.xpr` already has `ip_repo/` in its IP repository path. Open it, generate the bitstream, export the XSA and build `LED_Controller_test` in Vitis.
- **4B**: run `setup.m`, open `lms.slx` and use the HDL Workflow Advisor. The generated IP is in `hdl_coder_lms/hdl_prj/ipcore/lms_pcore_v1_0/`. `playback.m` lets you listen to the original, noisy and LMS-filtered audio (uncomment the one you want).
- **4C**: open `hls_nco/` as an HLS component in Vitis (`hls_config.cfg` has the settings). The exported IP is in `hls_nco/nco/hls/impl/ip/` and the synthesis report is in `hls_nco/nco/hls/syn/report/`.

Build output (`.gen`, `.runs`, HDL Coder `hdlsrc/`, HLS `syn`/`impl` RTL) is not in the repo, since the tools regenerate it.

## Team

Giang Vinh Huy, Đoàn Nhật Hoà, Nguyễn Lâm Minh Nhật, Nguyễn Quang Nhơn, Phạm Đình Phước

## License

MIT

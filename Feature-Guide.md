# Feature guide

### Tracking and shared signals
A Tracking instance runs one selected pipeline (face, body, hands/gestures, holistic, objects, optional GPU WholeBody). Add another instance for simultaneous modes. A Tracking Signal Receiver can consume fresh snapshots without another model; auto-frame follows landmarks from an upstream producer on the same source. Value Router drives OBS properties from signals and waves.

### Cutout, depth and control maps
Subject Cutout produces foreground separation with compatible U2Net, MODNet or Longpipe models. Depth Camera gives relative inverse depth and fog/depth-of-field controls. Preprocessors includes local image transforms and model-backed edge/depth maps. Optional libraries and models differ by build. Test input changes and missing-model behavior.

### Experimental native diffusion
Use the opt-in Generator or Live Diffusion build and a compatible local checkpoint. Appearance, motion and performance presets are momentary edits; they do not select models or start/save generation. Compact mode sets a 3072 MiB managed budget with CUDA and a selected tiny decoder. Cold admission remains advisory; free memory and toggle Generate or change resource settings after a headroom pause.

## Detailed references

- [README](https://github.com/myrqyry/live-latent-lab.sight/blob/42bc3280436017f3c248d2e6701808031db7fef5/README.md)
- [model downloads](https://github.com/myrqyry/live-latent-lab.sight/blob/42bc3280436017f3c248d2e6701808031db7fef5/docs/model-downloads.md)
- [release readiness](https://github.com/myrqyry/live-latent-lab.sight/blob/42bc3280436017f3c248d2e6701808031db7fef5/docs/release-readiness.md)
- [autoframing](https://github.com/myrqyry/live-latent-lab.sight/blob/42bc3280436017f3c248d2e6701808031db7fef5/docs/autoframing.md)
- [native preprocessor interface](https://github.com/myrqyry/live-latent-lab.sight/blob/42bc3280436017f3c248d2e6701808031db7fef5/docs/native-preprocessor-interface.md)
- [native diffusion](https://github.com/myrqyry/live-latent-lab.sight/blob/42bc3280436017f3c248d2e6701808031db7fef5/docs/native-diffusion.md)
- [RELEASE STATUS](https://github.com/myrqyry/live-latent-lab.sight/blob/42bc3280436017f3c248d2e6701808031db7fef5/RELEASE_STATUS.md)

---

Documented against [public source 42bc328](https://github.com/myrqyry/live-latent-lab.sight/tree/42bc3280436017f3c248d2e6701808031db7fef5) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/live-latent-lab.sight/blob/main/README.md).

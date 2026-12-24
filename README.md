# medical-ai

Drop a chest X-ray, get 18 model scores and an influence map computed on your own device, and ask a chatbot (Mun, an AI
assistant) about lung and heart findings. The chatbot answers in Vietnamese and cites its sources.

It also opens a CT or MRI scan (a DICOM folder, a ZIP of one, or a NIfTI file) as three planes and a 3D view. Nothing is
interpreted. On a computer, one button on a chest CT outlines the five lung lobes and the trachea with a model running
in the browser (TotalSegmentator, WebGPU); it can be wrong, above all in diseased lungs. Phones open the two sample CTs only.

**Live: https://medical-ai-web.havv-tools.workers.dev**

**For research and learning only. Not a medical device and not a substitute for a doctor.** A score is not the
probability of disease, the model does not detect tuberculosis, and it has not been evaluated by us on an outside test set.

## How it works

- The image is processed in the browser (ONNX Runtime Web and Rust compiled to WebAssembly) and is not sent anywhere.
- Questions go to four Cloudflare Workers: retrieval over a small corpus (vector and keyword search, then a reranker),
  and an answer from a model on Workers AI. No login; a daily and monthly limit applies per address.

## Repositories

This repository only groups three projects as Git submodules, with the same layout as the owner's workspace.

| Path | Repository | What it is |
|---|---|---|
| `react/apps/medical-ai` | [havv-workspaces/react-medical-ai](https://github.com/havv-workspaces/react-medical-ai) | The web app and the public Worker (TypeScript, React) |
| `rust/apps/medical-ai` | [havv-workspaces/rust-medical-ai](https://github.com/havv-workspaces/rust-medical-ai) | Image preprocessing (Rust) and the chatbot services (Rust gateway, TypeScript chat and retrieval) |
| `python/apps/medical-ai` | [havv-workspaces/python-medical-ai](https://github.com/havv-workspaces/python-medical-ai) | Model export, chatbot corpus and evaluation |

The submodule pointers are updated by hand, so they can lag behind the `dev` branch of each repository.

[Tiếng Việt](README.vi.md)

## Clone

```sh
git clone --recurse-submodules https://github.com/havv-workspaces/medical-ai.git
# already cloned without submodules:
git submodule update --init
```

The code can be read in full from this clone, but the web app does not build from it alone: it uses a shared UI library
that is private, and the model file has no release yet (it is exported with the Python project).

## License

Code: MIT. Model weights and documents have their own terms: see each repository.

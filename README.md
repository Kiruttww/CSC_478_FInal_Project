# CSC_478_FInal_Project

## Project overview

This project explores an end-to-end workflow for creating a wordless children's picture book from a short story. The notebooks experiment with using language models to extract story events, organize them into scenes, and write image prompts, then using text-to-image models to generate illustrations. The work focuses on story-to-scene planning, prompt design, image generation, and visual continuity between pages.

This is an experimental project rather than a packaged application. The notebooks are successive trials, and models may produce inconsistent characters, inaccurate actions, or other visual errors. Generated pages should be reviewed by a person.

## Set up

Run these commands from the repository root. They create and activate a virtual environment, then install the pinned packages from `requirements.txt`:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On Windows PowerShell, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

To make the environment available as a Jupyter kernel and launch JupyterLab:

```bash
python -m ipykernel install --user --name csc478-picture-book --display-name "Python (CSC 478 Picture Book)"
jupyter lab
```

Select **Python (CSC 478 Picture Book)** as the notebook kernel. When finished, leave the virtual environment by running `deactivate`.

> **Environment note:** The requirements are pinned and include large machine-learning and CUDA-related packages. Installation time, GPU support, and compatibility depend on your operating system, Python version, and NVIDIA driver. Use a Python version supported by the pinned packages and confirm that the installed PyTorch build works with your hardware.

## Experiments and notebook versions

The notebooks in [Experiments](Experiments/) document the development of the project. They are separate experiments, not necessarily a single linear application or interchangeable pipelines:

- `picture_book_starter(1).ipynb` and `picture_book_trial.ipynb` — initial pipeline exploration.
- `picture_book_v1_controlled_test.ipynb` and `picture_book_v2_prompt_ab.ipynb` — controlled and prompt-comparison experiments.
- `picture_book_v3_ip_adapter_test_FIXED.ipynb` — image-reference and IP-Adapter experiment.
- `picture_book_v4_1_reconstructed.ipynb`, `picture_book_v4_2_full_book.ipynb`, and `picture_book_v4_3_full_book.ipynb` — iterations toward a complete story-to-book workflow.
- `picture_book_v4_4_simplified.ipynb` — simplified V4 pipeline and scene-planning baseline.
- **`picture_book_v4_5_character_references.ipynb` — the latest version.** It reuses the V4.4-style planning workflow and tests FLUX.2 Klein with a generated reference image for each character, aiming to improve character continuity across pages.
- `text_extraction.ipynb` — a separate exploration of extracting scenes from story text.

## Latest version: V4.5

Open [Experiments/picture_book_v4_5_character_references.ipynb](Experiments/picture_book_v4_5_character_references.ipynb) to run the latest experiment. Its high-level workflow is:

1. Qwen3 extracts character and setting descriptions and visually depictable events from a selected story.
2. Qwen3 groups the events into a validated sequence of scenes.
3. The notebook builds prompts and saves the story plan and prompts.
4. FLUX.2 Klein creates character reference portraits, then generates the illustrated pages using the relevant portraits.
5. The notebook displays the pages so they can be reviewed in story order.

The notebook includes example `turtle`, `rabbit`, and `garden` stories. Its configuration cell controls the story, whether to generate images, output size, and whether character references are enabled. Setting image generation off allows the planning workflow to be used without running the image-generation stage.

### V4.5 requirements and hardware

V4.5's first setup cell installs a recent Diffusers version from Git and requests `transformers>=4.57.1,<5`. The repository requirements currently pin `transformers==5.17.0`, so the notebook setup cell changes that dependency after the base requirements install. Run that cell once in the notebook environment and restart the kernel as directed by the notebook.

Image generation in V4.5 requires an NVIDIA CUDA GPU and downloads model weights on first use. CPU offload is enabled, but it does not guarantee that the available GPU memory is sufficient. The notebook describes the full GPU pipeline as untested in this environment; if FLUX.2 Klein does not fit, V4.4 is the stated fallback. Character references may help continuity but do not guarantee consistent appearances or correct story actions.

## Outputs

Generated pages and planning artifacts are written to version-specific output directories under `Experiments/`, including `picture_book_output_v4_4/` and `picture_book_output_v4_5/`. V4.5 organizes output by story and can save the story bible, prompts, generated pages, and character references. These outputs and model downloads can require substantial disk space.
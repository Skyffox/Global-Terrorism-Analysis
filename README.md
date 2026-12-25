# Scientific Data Analysis project: Analysing Terrorist Attacks

An analysis of the Global Terrorism Database: when and where attacks happen, whether they follow
a pattern in time (Fourier analysis and hypothesis tests), where they cluster (DBSCAN), and whether
the number of attacks in a country correlates with its happiness score, trust in government or GDP
(World Happiness Report 2015-2017).

Contributors: Julius Wagt, Hendrik Huang, Martijn Messanella

## Contents
```
terror.ipynb          # The analysis notebook.
requirements.txt      # The Python packages the notebook needs.
figures/              # The figures produced by the notebook (see the note on results below).
```

## Data
The data files are not part of the repository (the `data/` folder is ignored by git). Download them from Kaggle,
which needs a free Kaggle account, and place them in a `data/` folder next to the notebook:

`data/globalterrorismdb_0718dist.csv` Global Terrorism Database, July 2018 release (about 150 MB):
                                      https://www.kaggle.com/datasets/START-UMD/gtd
`data/2015.csv, 2016.csv, 2017.csv`  World Happiness Report 2015, 2016 and 2017:
                                      https://www.kaggle.com/datasets/unsdsn/world-happiness

Kaggle downloads each dataset as a zip file; extract the files listed above from it. If a file is
missing, the notebook stops with a message that names the page to download it from.

The column names of the happiness files differ per year; the notebook normalises them, e.g.
"Economy (GDP per Capita)" and "Economy..GDP.per.Capita." both become economy_gdp_per_capita.

## Requirements
The notebook is written for current releases of the scientific Python stack; requirements.txt
lists the packages with the minimum versions it needs.

Use Python 3.9 to 3.13. `Basemap`, which draws the world maps and converts latitude and longitude to
map coordinates, supports no newer Python: its latest release (2.0.0) support up to up to Python 3.13. 

Install the packages with pip in a virtual environment, created with Python 3.13:

```
py -3.13 -m venv .venv          (Windows; on macOS and Linux: python3.13 -m venv .venv)
.venv\Scripts\activate          (Windows; on macOS and Linux: source .venv/bin/activate)
python -m pip install -r requirements.txt
```

Python 3.13 can be installed next to a newer version, from python.org or on Windows with
`winget install Python.Python.3.13`
Afterwards, `py -0` lists it among the installed versions.

`ffmpeg` is only needed to save the animation of the attacks over the years as a video; the
commented-out `to_html5_video` line in the notebook uses it. The interactive animation shown in the
notebook does not need it. `ffmpeg` is a separate program, not a Python package: install it with
your system's package manager, or `pip install imageio-ffmpeg` and point Matplotlib at the bundled
binary before saving the video:

```
import imageio_ffmpeg
plt.rcParams["animation.ffmpeg_path"] = imageio_ffmpeg.get_ffmpeg_exe()
```

## Running
Start Jupyter in this folder and run `terror.ipynb` from top to bottom:

```
jupyter notebook terror.ipynb
```

Set `SAVE_FIGURES = False` in the code cell after the imports to keep the notebook from overwriting the files in `figures/`. The random samples of the hypothesis tests use a fixed seed, so every run gives the same
result.
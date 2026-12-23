# StatStudio

**Version 1.0** · by **ChopChopBunny**, a secondary school mathematics teacher

An offline desktop app for teaching statistics. Type or paste some data, pick a graph, and show it live on the projector. It was built for classroom demonstrations with the Australian Curriculum v9 and QCAA courses in mind, using the conventions taught from the Cambridge textbooks.

![Box plots](docs/images/boxplot.png)

## What it does

| Graph | Highlights |
|---|---|
| **Histogram** | Automatic or custom bins; mean, median, mode, range, shape and outlier notes; two histograms side by side on the same bins and scale |
| **Box plot** | Horizontal or vertical; Min, Q1, median, Q3, Max and outlier labels; parallel box plots; mean marker |
| **Stem and leaf** | Single or back to back; split stems; key with units |
| **Dot plot** | One row per dataset on a shared axis |
| **Bar graph** | From counts or raw answers; compare datasets side by side; percentages; horizontal bars |
| **Pie chart** | Percentages, counts and sector angles; labels or legend |
| **Scatter plot** | Least-squares line with equation, r and r²; median-median line; draw your own line by eye; residuals and a residual plot; predict y for x, labelled interpolation or extrapolation |

Teaching tools:

- **Generate data** makes fresh data in several shapes (bell-shaped, skewed, uniform, bimodal), with an option to force outliers. Two sets of the same shape are never identical.
- **Random samples** splits a data set into samples that never share a value.
- **Click to edit**: click the title, an axis label or a sample name on the graph. **Right-click** a graph to change its colour; each sample can have its own.
- **Projects**: save data as projects, organise them in folders (drag and drop), and tick several to compare.
- Paste tables straight from Word, PowerPoint or Excel. A table with several columns can become one dataset per column.
- Copy the chart as an image, or save it as PNG, PDF or SVG. Light and dark chart themes, chart font and text size.
- Undo and Redo. **F9** hides the side panel to give the graph the whole window.

## The maths conventions

- **Quartiles**: Q1 and Q3 are the medians of the lower and upper halves of the ordered data. With an odd number of values the middle value is left out of both halves. (Example: 4, 5, 6, 6, 7, 8, 8, 9, 10, 10, 11, 12, 12, 13, 14 gives Q1 = 6, median = 9, Q3 = 12.)
- **Outliers**: a value more than 1.5 × IQR below Q1 or above Q3. A value exactly on the fence is not an outlier. Box plot whiskers stop at the furthest values inside the fences.
- **Histogram bins** include their lower edge and exclude their upper edge.
- **Correlation wording** (in the line under the scatter plot): |r| of 0.75 or more is strong, 0.5 or more moderate, 0.25 or more weak, otherwise little or no correlation. These cut-offs are collected in one function, `correlation_words`, if your course uses different ones.

## Entering data

The Data tab explains the layout for the graph you are on, and tells you how your data was read.

| Graph | What to type |
|---|---|
| Histogram, box plot, stem and leaf, dot plot | Numbers separated by spaces, commas or new lines. Letters and units such as `$` or `cm` are ignored. |
| Bar graph, pie chart | **Either** one answer per line (`red`, `blue`, `red`, which the app counts) **or** a category and its count (`Red 12`, `Blue 7`). Capitals and extra spaces don't matter. |
| Scatter plot | One point per line: x then y, separated by a space, comma or tab. Lines without two numbers (headings) are skipped. |

## Run it

You need Python 3.10 or newer with tkinter (the installers from python.org include it).

```
pip install -r requirements.txt
python statstudio.py
```

`python statstudio.py --version` prints the version.

## Build a portable Windows app

Double-click `build_exe.bat`. It makes its own clean environment, builds with PyInstaller, and leaves a folder `dist\StatStudio` (and a zip of it). Copy that folder anywhere. Your projects and settings are saved next to the program, so it runs from a USB stick. The build needs Python and an internet connection once.

The `.exe` is not code-signed, so some antivirus programs or school networks may warn about it. If that happens, run from source instead.

## Tests

```
run_tests.bat
```

or `python tests/test_statstudio.py`. The tests check the maths against hand-worked answers (quartiles, outliers, bins, stem and leaf, regression, median-median line), the data readers, and that every graph draws for awkward data such as one value, identical values, negatives and very large numbers. They need only matplotlib and no window, so they also run on a computer without a display.

## Known limits

- Made and tested on Windows. It is plain Python with tkinter and matplotlib, so it should run on macOS and Linux, but that has not been tested.
- The graph is drawn with matplotlib, so very large data sets (hundreds of thousands of values) take a moment to draw. Idle use is light.
- The default chart font is Lato if it is installed on the computer, otherwise matplotlib's default.
- Dot plots read best with fewer than about 400 values per dataset. Pie charts show one dataset; use the bar graph to compare.

## Credits and licences

StatStudio is released under the [MIT licence](LICENSE).

It uses [matplotlib](https://matplotlib.org/), and optionally [sv-ttk](https://github.com/rdbende/Sun-Valley-ttk-theme) and [darkdetect](https://github.com/albertosottile/darkdetect). The Windows build is made with [PyInstaller](https://pyinstaller.org/). Each keeps its own licence.

StatStudio is an independent project. It is not affiliated with or endorsed by QCAA, ACARA or Cambridge University Press.

Feedback and bug reports are welcome as GitHub issues.

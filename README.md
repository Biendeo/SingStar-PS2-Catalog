# SingStar PS2 Song Catalog

## What is this?

I've gone through and catalogued which songs appear in each of the 170 disc releases of SingStar on the PS2. These discs are enumerated on `redump.org`, and the repository simply defines a `YAML` file for each primary release describing which songs appear on disc. I've also done some bar charts and rendered it as a `pyvis` graph, which you can see in the `singstar.ipynb` Jupyter notebook.

I also wrote a blog write-up of what I've found so feel free to read it alongside using this repository: https://www.biendeo.com/posts/post-cataloguing-every-song-in-every-ps2-singstar-release/

## How do I run the notebook?

I've set this up with `uv`, so you should be able to execute this notebook [following the official documentation](https://docs.astral.sh/uv/guides/integration/jupyter/). In particular:

Create a kernel with:
```sh
uv run ipython kernel install --user --env VIRTUAL_ENV $(pwd)/.venv --name=project
```

Then start the server with:
```sh
uv run --with jupyter jupyter lab
```

The notebook will also output a file called `singstar-songs.html` which is a `pyvis` graph allowing you to explore the relations between games and releases.

## I've spotted an error!

I did this by hand (and a bit of machine OCR for the accent-heavy song titles), so there's bound to be errors all over the place. Feel free to raise a pull request correcting this data for me!
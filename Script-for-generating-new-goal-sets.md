After installation, you can launch `real-robots-generate-goals` to generate a file of goals.

```
Usage: generate_goals.py [OPTIONS]

  Generates the specified number of goals and saves them in a file.

  The file is called goals-REAL2020-s{}-{}-{}.npy.npz
  where enclosed brackets are replaced with the
  supplied options (seed, n_goals, n_obj) or 0.

Options:
  --seed    INTEGER  Generate goals using this SEED for numpy.random
  --n_goals INTEGER  Number of goals to be generated
  --n_obj   INTEGER  Number of objects in the environment
  --help             Show this message and exit.
```

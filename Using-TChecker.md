*Foreword:* this document describes how to use TChecker tools v0.3 and above.
For previous versions of TChecker, please refer to the [corresponding documentation](https://github.com/ticktac-project/tchecker/wiki/Using-TChecker-v0.2).

TChecker is a verification tool for timed automata and a plateform for testing
new algorithms. It implements several verification algorithms. This document
describes how to invoke these algorithms using the command line tools.
Currently, TChecker consists of four tools: `tck-syntax`, `tck-simulate`,
`tck-reach` and `tck-liveness`. Running the tools with command-line option `-h`
lists all available command-line options.

1. [The workflow](#the-workflow)
1. [The tool `tck-syntax`](#the-tool-tck-syntax)
1. [The tool `tck-simulate`](#the-tool-tck-simulate)
1. [The tool `tck-reach`](#the-tool-tck-reach)
1. [The tool `tck-liveness`](#the-tool-tck-liveness)

# The workflow

Verification algorithms take as input models written in the TChecker file format.
This file format has 

# The tool `tck-syntax`

The tool `tck-syntax` implements several analysis on TChecker files: syntax
check, model transformation, etc. Launching the tool with option `-h` yields the
list of features:

```
Usage: ./src/tck-syntax [options] [file]
   -c          syntax check (timed automaton)
   -p          synchronized product
   -t          transform a system into dot graphviz file format
   -j          transform a system into json file format
   -o file     output file
   -d delim    delimiter string (default: _)
   -n name     name of synchronized process (default: P)
   -h          help
reads from standard input if file is not provided
```

- Syntax check is performed when option `-c` is specified. `tck-syntax` checks
  that the input file contains a syntactically valid description of system of
  timed automata and reports all errors and warnings.
- Model flattening (synchronized product) consists in transforming a model with
  several concurrent (timed) processes in an equivalent model with a single process
  (but the exact same runs). This feature is selected with option `-p`. Then, option
  `-o` selects the output file, option `-n name` sets the name of the resulting
  process, and option `-d delim` sets the delimiter used to build state and
  event names in the resulting process.
- Options `-t` and `-j` allow to translate the TChecker model as a graphviz DOT file
  and as a JSON file respectively. The output file is specified with option `-o`.

# The tool `tck-simulate`

The tool `tck-simulate` is a simulator of timed automata models. It can do randomized simulation as well as interactive simulation. It also outputs the simulation trace using the graphviz DOT file format if asked to

Launching the tool with option `-h` lists the features implemented in the tool:

```
Usage: tck-simulate [options] [file]
   -i          interactive simulation
   -r N        randomized simulation, N steps
   -o file     output file for simulation trace
   -h          help
reads from standard input if file is not provided
```

- options `-i` and `-r` allow to select interactive or randomized simulation. Exactly one of them should be selected. The randomized simulation (`-r`) should be provided a maximum number of steps. Notice that it is possible to use randomized selection at any time during the interactive simulation.
- the output file is set with option `-o`. The simulator outputs the simulation trace using the graphviz DOT file format in the output file. By default, it will write on the standard output.

# The tool `tck-reach`

The tool `tck-reach` implements several reachability algorithms:

- `reach` which is the standard reachability algorithm on the abstract zone
  graph.
- `covreach` which extends the previous algorithm with state covering w.r.t.
  zone inclusion. This is the standard algorithm for reachability analysis of
  timed automata, which is implemented in other tools like UPPAAL.
- `concur19` which implements the algorithm presented in: R. Govind, Frédéric
  Herbreteau, B. Srivathsan, Igor Walukiewicz: *Revisiting Local Time Semantics
  for Networks of Timed Automata*. CONCUR 2019: 16:1-16:15

Launching the tool with option `-h` yields a list of features:
```
Usage: tck-reach [options] [file]
   -a algorithm  reachability algorithm
          reach:     standard reachability algorithm over the zone graph
          concur19:  reachability algorithm with covering over the local-time zone graph
          covreach:  reachability algorithm with covering over the zone graph
   -C out_file   output a certificate (as a graph) in out_file
   -h            help
   -l l1,l2,...  comma-separated list of searched labels
   -s bfs|dfs    search order
   --block-size  size of allocation blocks
   --table-size  size of hash tables
reads from standard input if file is not provided
```

- `-a` selects the reachability algorithm. This option is mandatory.
- `-C file` outputs in `file` a certificate of reachability/non-reachability as
  a graph that represents all reachable states and all runs of the timed
  automaton.
- `-l` specifies a list of labels. The reachability algorithms search for a state
  that has all the specified labels. If no label is specified, the algorithms
  compute the entire state-space of the timed automaton.
- `-s` selects a search order for the algorithms which can be either
  breadth-first search (bfs) or depth-first search (dfs)
- `--block-size` specifies the size of allocation blocks. TChecker uses pool
  allocators and garbage collection. Increasing the size of allocation blocks
  results in allocating more objects (states, zones, etc) at a time. This may
  increase memory consumption by allocating more memory that actually needed,
  however, on this will decrease the number of garbage collections. Hence, we
  recommend to increase the size of allocation blocks for big models.
- `--table-size` specifies the size of hash tables. The performances of TChecker
  rely on the absence of collisions in hash table. Thus, we recommend to
  increase the size of hash tables for big models.

# The tool `tck-liveness`

The tool `tck-lievess` implements several liveness verification algorithms:

- `couvscc` is based on Couvreur's SCC-decomposition based algorithm (please,
  refer to: J-M Couvreur. On-the-fly verification of linear temporal logic. In
  Proc. Formal Methods, LNCS 1708, pp. 253-271, 1999). 
- `ndfs`

Launching the tool with option `-h` yields a list of features:
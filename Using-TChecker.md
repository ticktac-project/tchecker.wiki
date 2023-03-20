*Foreword:* this document describes how to use TChecker tools v0.3 and above.
For previous versions of TChecker, please refer to the [corresponding documentation](https://github.com/ticktac-project/tchecker/wiki/Using-TChecker-v0.2).

TChecker is a verification tool for timed automata as well as a plateform for
testing new algorithms. It implements several verification algorithms. This
document describes how to invoke these algorithms using the command line tools.
Currently, TChecker consists of four tools: `tck-syntax`, `tck-simulate`,
`tck-reach` and `tck-liveness`. Running the tools with command-line option `-h`
lists all available command-line options.

- [The workflow](#the-workflow)
- [The tool `tck-syntax`](#the-tool-tck-syntax)
- [The tool `tck-simulate`](#the-tool-tck-simulate)
- [The tool `tck-reach`](#the-tool-tck-reach)
- [The tool `tck-liveness`](#the-tool-tck-liveness)

# The workflow

The first step in order to use these tools consists in writing a model that
complies with the [TChecker input format](https://github.com/ticktac-project/tchecker/wiki/TChecker-file-format).
We recommend using the tool `tck-syntax` with option `-c` to check that the model is
syntactically correct (please refer to [The tool `tck-syntax`](#the-tool-tck-syntax)) below.

Please notice that TChecker input files consist in a list of declarations (of variables,
processes, locations, edges, etc). Each of these declarations is terminated by an optional
list of attributes. For instance, the declaration below defines an edge in process `P`
from location `r` to location `s`, with event `e`. This declaration is terminated by
a list of attributes: `provided` with value `x<1`, and `foo` with value `bar`. TChecker
interprets the attribute `provided`  as the guard of the edge (please refer to
[TChecker input format](https://github.com/ticktac-project/tchecker/wiki/TChecker-file-format)
for details). However, `foo` is unknown and thus uninterpreted. TChecker does not have fixed
list of valid attributes: it is valid to add new  attributes like `foo` in order to use them
in your own algorithms implemented in TChecker. However, as a result, a typo such as `povided`
instead of `provided` is not detected as a syntax error by TChecker tools but as an
unknown attribute that will be ignored by the algorithms that are currently implemented.
Such misspelling can still be detected by running `tck-syntax -c` as the tool issues a warning
for every attribute name that is unknown to TChecker.

```
edge:P:r:s:e{provided: x<1 : foo: bar}
```

Once a syntactically correct model has been written, it is generally a good idea to use
the simulator `tck-simulate` to check that the model behaves as expected. It is
particularly useful to check that synchronisations of events work as expected. Please,
notice that events which do not appear in a synchronization occur asynchronously.

Finally, the verification tools `tck-reach` and `tck-liveness` can be used to assess that
the model satisfies its specification.

The description of tools below correspond to the latest version of the tools in the repository. It may slightly differ to the version of the tools in the latest release. Each tool can be run with option `-h` to get a description of its features.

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

- `reach` which is the standard reachability algorithm: depth-first search or breadth-first search on the abstract zone graph.
- `covreach` which extends the previous algorithm with state covering w.r.t.
  zone inclusion. This is the standard algorithm for reachability analysis of
  timed automata, which is implemented in other tools like UPPAAL.
- `concur19` which implements the algorithm presented in: R. Govind, Frédéric
  Herbreteau, B. Srivathsan, Igor Walukiewicz: *Revisiting Local Time Semantics
  for Networks of Timed Automata*. CONCUR 2019: 16:1-16:15

Launching the tool with option `-h` yields a list of features:
```
Usage: ./build/src/tck-reach [options] [file]
   -a algorithm  reachability algorithm
          reach      standard reachability algorithm over the zone graph
          concur19   reachability algorithm with covering over the local-time zone graph
          covreach   reachability algorithm with covering over the zone graph
   -C type       type of certificate
          none       no certificate (default)
          graph      graph of explored state-space
          symbolic   symbolic run to a state with searched labels (if any)
   -h            help
   -l l1,l2,...  comma-separated list of searched labels
   -o out_file   output file for certificate (default is standard output)
   -s bfs|dfs    search order
   --block-size  size of allocation blocks
   --table-size  size of hash tables
reads from standard input if file is not provided
```

- `-a` selects the reachability algorithm. This option is mandatory.
- `-C` selects the type of reachability certificate. Choosing `graph` outputs a graph representation of the part of the state-space that has been explored, whereas choosing `symbolic` will output a symbolic run to a state with searched labels. Observe that the certificate of unreachability is always output as a graph representation of the state-space. Choosing `symbolic` implies restricted covering in algorithms `concur19` and `covreach` which may lead to bigger unreachability certificates, hence memory usage.
- `-o file` outputs the certificate in `file`. By default, the certificate, if required, is written on the standard output.
- `-l` specifies a list of labels. The reachability algorithms search for a state that has all the specified labels. If no label is specified, the algorithms compute the entire state-space of the timed automaton.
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

The tool `tck-liveness` implements several liveness verification algorithms:

- `couvscc` is based on Couvreur's SCC-decomposition based algorithm as described in Andreas Gaiser, Stefan Schwoon: Comparison of Algorithms for Checking Emptiness on Büchi Automata. MEMICS 2009
- `ndfs` is the standard nested depth-first search algorithm with the optimisations presented in Andreas Gaiser, Stefan Schwoon: Comparison of Algorithms for Checking Emptiness on Büchi Automata. MEMICS 2009

Launching the tool with option `-h` yields a list of features:

```
Usage: ./build/src/tck-liveness [options] [file]
   -a algorithm  liveness algorithm
          couvscc    Couvreur's SCC-decomposition-based algorithm
                     search an accepting cycle that visits all labels
          ndfs       nested depth-first search algorithm over the zone graph
                     search an accepting cycle with a state with all labels
   -C            output a certificate (explored state-space) as a graph
   -h            help
   -l l1,l2,...  comma-separated list of accepting labels
   -o out_file   output file for certificate (default is standard output)
   --block-size  size of allocation blocks
   --table-size  size of hash tables
reads from standard input if file is not provided
```

- `-a` selects the livenes verification algorithm. This option is mandatory.
- `-C` asks for a certificate to be output. The certificate is a graph representation of the explored path of the state-space.
- `-o file` outputs the certificate in `file` (if required).
- `-l` specifies a list of labels. The `ndfs` algorithm searches for run with a state with all the labels in the list, that occurs infinitely often. The `couvscc` algorithm searches for an SCC that contains all the labels in the list (although they may appear on distinct states in the SCC). If no label is specified, the algorithms compute the entire state-space of the timed automaton.
- `--block-size` specifies the size of allocation blocks. TChecker uses pool
  allocators and garbage collection. Increasing the size of allocation blocks
  results in allocating more objects (states, zones, etc) at a time. This may
  increase memory consumption by allocating more memory that actually needed,
  however, on this will decrease the number of garbage collections. Hence, we
  recommend to increase the size of allocation blocks for big models.
- `--table-size` specifies the size of hash tables. The performances of TChecker
  rely on the absence of collisions in hash table. Thus, we recommend to
  increase the size of hash tables for big models.

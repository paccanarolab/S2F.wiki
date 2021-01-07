### Using a configuration file

Due to the number of parameters that can be set for S2F, the easiest way to running it is to create a configuration file, which should then be provided to the `predict` 
command using the `--run-config` argument:

```bash
./S2F.sh predict --run-config my_organism.conf
```

An example configuration file is provided with the default values:

```ini
[configuration]
config_file = ~/.s2f.conf
alias = test
obo = ~/go.obo
fasta = ~/test.fasta
cpu = infer

[graphs]
combined_graph = compute
graph_collection = compute
homology_graph = compute

[seeds]
interpro_output = compute
hmmer_output = compute

[blacklists]
hmmer_blacklist = compute
transfer_blacklist = compute

[functions]
goa_clamp = compute
```

A description of each option is provided in the following table:

| Option | Description |
| --- | --- |
| `config_file` | location of the installation configuration file that will be loaded. If not provided, the default configuration file will be loaded |
| `alias`| Name of the prediction run |
| `obo`| Path to the `go.obo` file to use |
| `fasta`| Path to the protein sequence file |
| `cpu`| Number of CPUs to use for parallelisable computations |
| `transfer_blacklist`| a list of identifiers from which no transference will be done |
| `hmmer_blacklist` | a list of identifiers that will be ignored from the HMMer result list |
| `graph_collection` | provide a STRING graph collection manually to avoid building one |
| `combined_graph` | manually provide a combined graph to avoid its construction (overwrites `graph_collection`) |
| `homology_graph` | manually provide a homology graph file, avoiding its computation |
| `interpro_output`| manually provide InterPro output file and therefore avoid its computation |
| `hmmer_output`| manually provide HMMer output file and therefore avoid its computation |
| `goa_clamp` | provide a set of ground truth functional associations, these associations will be clamped (set to `1`) into the diffusion seed. The format of this file is: `PROTEIN_ID<tab>GO_ID` |


### Predict command line options

If preferred, the options listed above are also supported as command line arguments.

| Option | Description | Default Value |
| --- | --- | --- |
| `--run-config` | path to the run configuration file (**overrides all other arguments**)
| `--config-file` | location of the installation configuration file that will be loaded. If not provided, the default configuration file will be loaded | `s2f.conf` (found in the script's directory) |
| `--alias`| Name of the prediction run ||
| `--obo`| Path to the `go.obo` file to use ||
| `--fasta`| Path to the protein sequence file ||
| `--cpu`| Number of CPUs to use for parallelisable computations | `infer` |
| `--interpro-output`| manually provide InterPro output file and therefore avoid its computation | `compute` |
| `--hmmer-output`| manually provide HMMer output file and therefore avoid its computation | `compute` |
| `--transfer-blacklist`| a list of identifiers from which no transference will be done | |
| `--hmmer-blacklist` | a list of identifiers that will be ignored from the HMMer result list | `compute` |
| `--graph-collection` | provide a STRING graph collection manually to avoid building one | `compute` |
| `--combined-graph` | manually provide a combined graph to avoid its construction (overwrites `--graph-collection`) | `compute` |
| `--homology-graph` | manually provide a homology graph file, avoiding its computation | `compute` |
| `--goa-clamp` | provide a set of ground truth functional associations, these associations will be clamped (set to `1`) into the diffusion seed. The format of this file is: `PROTEIN_ID<tab>GO_ID` | `compute` |

### Expexted output and runtime

Several files will be written to the output folder configured at installation. A directory named with the `--alias` will be created and output files will be written into it. 

For a complete run (which includes the pairwise alignment of the provided proteome against the entire STRING database), the total runtime will take between 5 and 10 hours on a computer with 12 cores. If InterPro and HMMER output files are provided, these steps will be skipped, saving around 1 to 2 hours of runtime. The sequence alignment is cached by default, if results need to be regenerated, the runtime will take around 2 hours. The memory requirements vary greatly depending on the number of proteins on the input FASTA file, and the number of interactions that are transferred to the combined network. For bacteria up to 4000 proteins, 64GB of RAM should be enough. 
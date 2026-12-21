# Bashrc

To ensure that data and code created within CDNI projects can be appropriately shared with collaborators, configure your `.bashrc` as described below. This only needs to be completed once.

Open your `.bashrc` file with a text editor, e.g. `emacs ~/.bashrc` or `geany ~/.bashrc`.

Set umask to 002. The umask is the default permission applied to the files you create. Permissions are how self, groups (like `faird`) and other users can be given read, write, and execute access. With 002, self and group members can be given those permissions but no one else.

You will also need to add the path to the s3policy_bin, which you can read more about on [our S3 page](s3.md#granting-bucket-access).

Close the file and open a new terminal to apply the changes.

Here is a template for what your `.bashrc` should look like. You can add more as you use MSI more and determine what would be helpful.

```bash
# .bashrc startup script for login shells
#

# Set your umask.
umask 002  

# Set the prompt.
PS1="\u@\h [\w] % "

# Add your aliases here.
# alias s='ssh -X'

# Set your environment variables here.
# export VISUAL=vim
export PATH="/projects/standard/faird/shared/code/internal/utilities/s3policy_bin/:$PATH"

# Uncomment the if statement below to enable bash completion.
# if [ -f /etc/bash_completion ]; then
#  source /etc/bash_completion
# fi

# Load modules here
# module load
```

## Helpful Additions

Here are some potentially helpful additions to your `.bashrc`.

??? note "grephist"
    Developed by Greg Conan, `grephist` keeps a running log of every command you run on MSI (with timestamps) and lets you search through that history by keyword. It saves all commands to `~/.history.txt` in your home directory.

    Usage: `grephist <search_term>`

    By default, returns the 10 most recent matches. To return more, use `-n <# lines to return>`.

    ```bash
      grephist() 
      
      { # Search through my most recent commands
        touch ~/.history.txt

        # Default values for input arguments
        to_show=10;   # -n
        to_check=50000; # -d

        search_for=(); # List of terms to search through command history for
        filter_out=(); # List of terms to exclude from search results

        search_fn="tail" # By default, show the NEWEST (MOST RECENT) commands

        while [ "${1}" != "" ]; do # Iterate over all input args
            case ${1} in
            -n | --lines) # Number of results to echo in output
                shift
                to_show=${1}
                ;;
            -d | --depth) # Number of commands in history to check
                shift
                to_check=${1}
                ;;
            -v | -x | --exclude) # Term to exclude from search results
                shift
                filter_out=(${filter_out[@]} "${1}");
                ;;
            -i | --initial | --inverted | --head) # Show OLDEST commands
                search_fn="head"
                ;;
            -h | --help)
                echo "Usage: grephist [-n lines] [-d depth] [SEARCH_TERM_1] [SEARCH_TERM_2]... -v [EXCLUDE_TERM_1] -v [EXCLUDE_TERM_2]...
    Search through entire command history to find specific term(s) in past commands,
    and then echo the most recent commands to use the term(s).
    Options:
        -d, --depth:      Number of commands in command history to check. Default: ${to_check}
        -n, --lines:      Number of lines to echo in output. Default: ${to_show}
        -v, -x, --exclude:   Search term(s) to filter out.
        -i, --inverse, initial Include this flag to search OLDEST commands. Otherwise, will search NEWEST.
    ";
                return 1
                ;;
            *)
                search_for=(${search_for[@]} "${1}");
            esac
            shift
        done

        # Type validation: Ensure that -n and -d are integers
        for eachinput in $to_show $to_check; do
            if ! $(is_valid_whole_number $eachinput); then
                echo "Error: ${eachinput} is not a positive integer." >> /dev/stderr;
                return 1;
            fi
        done

        # Get contents of command-history text file
        search_cmd="${search_fn} $(fullpath ~)/.history.txt -n ${to_check}"

        # Filter for each search term
        for each_term in ${search_for[@]}; do
            search_cmd="${search_cmd} | grep ${each_term}";
        done

        # Filter out search terms
        for exclude_term in ${filter_out[@]}; do
            search_cmd="${search_cmd} | grep -v ${exclude_term}";
        done

        # Display the result
        search_cmd="${search_cmd} | ${search_fn} -n ${to_show}"
        eval ${search_cmd}
    }

    is_valid_whole_number() {
        [[ "${1}" =~ ^[0-9]+$ ]]; return ${?};
    }

    fullpath() {
        if [ $# -ne 0 ]; then
            for eacharg in "$@"; do
                if [ -f $eacharg ] || [ -d $eacharg ]; then
                    fullpath_convert $eacharg
                else
                    echo "Error: ${eacharg} not found." >> /dev/stderr;
                fi
            done
        else
            fullpath_convert ${PWD};
        fi
    }

    fullpath_convert() {
        inpath=${1};
        abs_inpath=$(realpath ${inpath});
        if [ "$(echo $abs_inpath | grep /panfs/ | grep /groups/)" = "" ]; then
            echo $abs_inpath
        else
            echo /home/${abs_inpath#*/panfs/*/groups/?/};
        fi
    }

    # Automatically save every command into a text file to save history
    PROMPT_COMMAND='echo "$(date +"%Y-%m-%d %H:%M") $(history | tail -n 1)" >> ~/.history.txt'
    ```

??? note "ttouch"
    A wrapper around the standard `touch` command that automatically grants read/write/execute permissions to both the owner and group. Useful for creating scripts that collaborators in the same group can immediately run without a separate `chmod` step.

    Usage: `ttouch <filename>`

    ```bash
    # When creating a file with touch, automatically make it executable
    ttouch() {
        touch "$1" && chmod gu+x "$1" 
        }
    ```

??? note "Shortcuts"
    Shortcuts are helpful variables and aliases for commonly used lab paths and commands. Read more about the [difference between aliases and variables](https://stackoverflow.com/questions/7342735/bash-command-whats-the-difference-between-a-variable-and-an-alias).

    - `lab_conda="/projects/standard/faird/shared/code/external/envs/miniconda3/load_miniconda3.sh"`
        * Or you could just add `source /projects/standard/faird/shared/code/external/envs/miniconda3/load_miniconda3.sh` to automatically enter the labwide conda environment on login.
    - `get_access="/projects/standard/faird/shared/code/internal/utilities/MSI-utilities/s3_get_x500/get_x500.sh"`
    - `wb='wb_command'`
    - `scue='squeue -al --me'`

??? note "Modules"
    You can have modules automatically loaded by adding `module load <name>` lines to your `.bashrc` (e.g. `module load matlab`). MSI recommends keeping auto-loaded modules to ~5 or fewer, as loading too many by default can cause conflicts with other scripts, environments, or pipelines. The modules you load will depend on the type of work you do. See the [modules page](modules.md) for commonly used options.

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).

# VScode

I'm getting disconnected from the server due to either OOM or too many spawned processes

https://github.com/microsoft/vscode-remote-release/issues/10804 suggests that it may be telemetry?

Disabled all telemetry

Also seeing javascript 'node' processes as the culprit

Disabling telemetry didn't seem to matter. I've started using salloc to get an allocation and connecting straight to that node.

## Connecting VScode to igm servers
Emily got error:
`could not establish connection to 'node': the remote host oes not meet the pre-requisites for running the VS Code server.`

Solution: install older version of vscode :-| due to OS being too old

> Starting with VS Code release 1.99 (March 2025), the prebuilt servers distributed by VS Code are only compatible with Linux distributions that are based on glibc 2.28 or later. These include for example, Debian 10, RHEL 8, or Ubuntu 20.04.

## Connecting VSCode to HPC inside of a container for sandboxing
I want to use Claude code, but inside of a sandbox. If I connect VScode directly to the HPC Claude is operating out of whatever folder I'm in and an touch anything I can. Instead I'm going to get a compute node with salloc and then connect VSCode directly to a container as a sandbox.

### Setup
Make files to hold images and configuration files. This is outside of any project folder so Claude cannot change it.

`mkdir -p ~/bin ~/images ~/.sandbox/conf ~/.sandbox/state ~/.sing_rv_cache`

Get a container to use as the default container. Update tag to whatever is most current.

`apptainer pull ~/images/default.sif docker://ghcr.io/kidcancerlab/r4_6_0:dc11f8c`

Add this to your vscode ssh config file. Update the Host, HostName and User fields as needed. 

* Make sure that Host is text with no dashes, followed by `-*` like in the example below. The project folder name is regex'd as everything following the first dash.

```
Host n19_sandbox-*
  HostName r1pl-hpcf-n19
  User mvc002
  RequestTTY yes
  RemoteCommand ~/bin/sandbox %n
  ForwardX11 yes
  ForwardX11Trusted yes
```

~/bin/sandbox is a bash script that defines container bound folders and the .sif file to use. Copy this script into your ~/bin/ folder. A copy is available in random_scripts/sandbox/ folder of this repo.

- Run `chmod +x ~/bin/sandbox` to make it executable
- Update the `proj` variable to point to your project parent folder. This is the folder just above your project folders so that if you were in this folder you could ls and see all of the folders with your projects.
- Update the `name` variable to match your VScode ssh config Host field above
- Update your default container

Update your vscode settings json

- `"remote.SSH.enableRemoteCommand": true`

If you want specific bound folders or a different image for a project folder, make a config file of it in `~/.sandbox/conf/` using the project folder name.

  - `touch ~/.sandbox/conf/my_cool_project.conf

Note that the file must match the associated project folder exactly. Note I'm using `:ro` below to make the binding read only.
```
IMAGE="$HOME/images/other.sif"
EXTRA_BINDS=("/data/reference:/data/reference:ro")
```

### Connecting to the sandbox

Pick the project that you want to connect to. It's folder name inside of your project parent directory is used as `<project>` in the example below.

- Set up salloc on the node specified in your ssh config file (n19 in the example above)
- In VS Code, run "Remote-SSH: Connect to Host..." and type `n19_sandbox-<project>`.
  - Unfortunately, this name will not show up as a selectable option, you have to manually type it in.
- The first connection is slow because it installs the VS Code server into the state directory.
  - It also needs to re-install remote VScode extensions.
- Go to "open folder" and open /project which is where your project folder is bound.
- Double check that you are in the container. Your terminal should say `Apptainer>` and you should be only able to access the bound folders.

### Safety rules

- Never put the config, launcher script, or images inside a directory bound read-write into the container. The script sources the conf on the host, so a writable conf means Claude could run unsandboxed code.
- Keep the project in git and push regularly, since /project is the one place Claude can write freely. Make sure your data has backups or snapshots.
- Leave Claude Code's permission prompts on, and don't use --dangerously-skip-permissions.
- This is a guardrail against accidents, not a security boundary against a determined attacker.

# WinSCP
To get files to open instead of edit when double clicked: Options > Preferences > Panels > Double-Click > Operation to perform on double-click: Open

# Figshare downloading files
Find the item number, which is at the end of the download link

Put that into this: wget -O my_file.qs "https://ndownloader.figshare.com/files/item_number_here"

# Illumina demultiplexing of 10x data

For flex data (SI-TS-**) use I7 normal and I5 reverse compliment

# DNA nexus

### DNAnexus app building

source ~/virtualEnvs/dnanexus/bin/activate
dx login # login to server, choose which project to attach to
dx build # build app from the json and associated file(s)
deactivate

Examples in random_scripts/DNA_nexus

To use, either upload to project or copy from another project.

Click on app in folder on dna nexus site, select settings. When looking for files, make sure you select "Current folder and subfolders" or whatever so you can see your files.

### downloading

# load environment
source dnanexus/bin/activate

# login
dx login

dx ls OS_stratification_2025_05_19/BAM/*RNA-Seq.bam \
  | perl -pe 's/ .+//' \
  > misc/RNAseq_bam_files.txt

dx describe --json --multi OS_stratification_2025_05_19/BAM/*RNA-Seq.bam.bai \
  > misc/RNAseq_file_metadata.json

dx download works well too, but had issues where md5sums were missing from the file metadata and the file was empty.

Ended up using
dx make_download_url ${file_id} and then wget -c in a loop in 26_stratification_data project


## Unmute zoom when signing in on podium through phone
Push *1 (bottom left of dialer keypad)
Brings up menu on far screen (for us)
hit 2 to unmute mic
Hit * again to hide menu
